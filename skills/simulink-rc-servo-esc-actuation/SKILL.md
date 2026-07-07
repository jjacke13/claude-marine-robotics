---
name: simulink-rc-servo-esc-actuation
description: Use when driving an R/C servo, hobby ESC, or DC propulsion motor from Simulink — building the ACT stage of a robot model on EITHER an Arduino (Standard Servo Write pin-PWM) OR a Raspberry Pi (PCA9685 PWM pHAT over I2C), scaling a setpoint to 0–180, sizing actuator power, or debugging servo jitter / Arduino brownout / resets under motor load. Covers PWM timing (1–2 ms @ 50 Hz), twin-vs-hardware command scaling, separate-supply + common-ground power discipline, and the RPi I2C servo-driver (PCA9685 init + angle→tick→bytes). From MIT 2.017J ACT Labs (Tutorial 3 Arduino, Tutorial 5 Raspberry Pi pHAT).
---

# Driving R/C Servos & ESCs from Simulink/Arduino

**v0.2 — grows as we learn.** The ACT-stage how-to for hobby actuators, now spanning **two deploy targets** (Arduino pin-PWM, Raspberry Pi PCA9685 pHAT over I2C). *(Derived from the 2.017 ACT labs — Tutorial 3 Arduino + Tutorial 5 RPi pHAT — + the bench deploy; not yet subagent-pressure-tested.)*

## The core abstraction
An R/C servo AND a hobby ESC accept the **same** command: a **50 Hz pulse train, pulse width 1.0–2.0 ms** (1.5 ms = neutral). So in Simulink BOTH are a **Standard Servo Write** block taking an integer **0–180**:
- **Servo** → 0–180 = absolute shaft angle. *The closed loop is INSIDE the servo* (DC motor + gearbox + feedback pot + IC); you just supply the setpoint.
- **ESC** → 0–180 = reverse … **neutral (90) = STOP** … forward (open-loop velocity). The ESC converts pulse width to linear motor speed; neutral is mid-pulse, not zero.
- **Differential drive** = speed differential between two ESC channels (equal = straight, opposite = spin, differential = arc).

## ★ Same abstraction, two platforms — how the 1–2 ms pulse is actually generated
The 0–180 / 50 Hz / 1–2 ms abstraction is **platform-independent**; the *leaf that synthesizes the pulse* is not. Keep that leaf behind a clean `Angle(0–180)` interface (a **Subsystem Reference**, e.g. `Drive_Servo.slx`, instantiated once per servo) and you can swap the entire hardware backend without touching Sense/Think — the whole point of COMPLEX→SIMPLE + interface-first.

- **Arduino (Tutorial 3):** `Standard Servo Write` (pin) — the Servo library times the pulse on an MCU pin directly. One block, done.
- **Raspberry Pi (Tutorial 5):** Linux SBC, **no reliable per-pin servo PWM / no hard real-time** → offload PWM to a dedicated chip: a **PCA9685 16-channel PWM driver on a "pHAT"**, driven over **I2C (addr `0x40`)**. The `Standard Servo Write` block is replaced by a hand-built I2C servo driver:

  **`Drive_Servo` subsystem reference (RPi):**
  1. **`Initialize Function`** (Simulink Initialize-event subsystem via an **Event Listener** — runs ONCE at start) = textbook PCA9685 bring-up, three I2C writes:
     - MODE1 `0x00` ← `0x10` (**SLEEP** — prerequisite to change the prescaler)
     - PRESCALE `0xFE` ← `0x79` (=121 → **50 Hz**: `round(25 MHz/(4096·50)) − 1`)
     - MODE1 `0x00` ← `0x20` (**wake + AUTO-INCREMENT (AI)** so a 4-byte burst lands in consecutive registers)
  2. **Per step:** `Saturate 0–180` → MATLAB Function `angle_to_bytes`: `tick = round(205 + angle/180·205)` (12-bit, **205=1.00 ms … 308=1.50 ms … 410=2.00 ms** of a 4096-count period) → split low/high bytes → **I2C burst-write `[ON_L=0, ON_H=0, OFF_L, OFF_H]`** to `RegisterAddress = 0x06 + channel·4` (the channel's `LEDn_ON_L`; one `Drive_Servo.slx` drives two channels — **rudder ch3, prop ch1** — because `channel` lives on each parent instance's mask).
- **★ Rate decoupling (the controls subtlety):** the model + the I2C write run at the **model rate (here 10 Hz, FixedStep 0.1 — the write inherits `-1`, NOT a self-set Ts)**, but the PCA9685 **latches the OFF-tick and free-runs the 50 Hz PWM carrier in hardware** — the MCU only updates *duty*, so **loop rate ≠ PWM rate**. Init must precede any drive write. Open-loop (no servo feedback); `Saturate` is the only range guard; I2C bus latency/jitter caps actuator-update determinism.
- **Deploy mechanics differ too:** target **Raspberry Pi (64-bit) / Embedded Coder (`ert.tlc`)**, run via **Monitor & Tune (external mode)** — not Arduino's build-and-flash. Hardware I/O = MATLABSystem blocks from the RPi support package (**GPIO Read** for a real E-stop switch, the Pi's **onboard green ACT LED `led0`** as the heartbeat). *(Per-block `BoardProperty` may disagree (Pi 4 vs Pi 5) — harmless; the model's config `HardwareBoard` governs the actual build.)*
- **Architecture stays put:** Sense (pots→0–1024, GPIO E-stop) and Think (`÷5.688` scale, the E-stop run-gate, switch-to-`512`→`90`=neutral) are **byte-for-byte identical** to the Arduino model. Only the actuator leaf changed. *That* is the dividend of designing to an interface.
  - ⚠ **Read the gate's polarity, not its name** (the team caught this): the dual E-stop is a **run-permissive AND of two *healthy* (active-LOW, 1=not-engaged) signals** — `enable = REALestop AND Pi-E-Stop` — so engaging **either** switch drops enable→0 and the command Switch selects `512`→`90`=neutral. It *behaves* like "either stops it," but the signal named `EitherE-Stop` is an **AND**, not an OR — verify the wiring, don't trust the label.

## ★ Command scaling — verify per half (the #1 trap)
Twin and deployed code are structurally identical but the scaling/neutral constants **differ on purpose**, because the source and the meaning of "stop" differ:
- **Digital twin:** model signal `−90..+90` → **+90** → `0..180`. E-stop replaces cmd with **0**.
- **Hardware:** Analog Input returns **0–1024** (0–5 V, single) → **÷5.7** → `0..180`. E-stop routes constant **512** → `512/5.7 ≈ 90 = neutral` (center / ESC stop), **NOT 0**.

Resolve the numeric path on **each half independently** (read the resolved constants / `CompiledSampleTime`). Never assume twin constants port to the Arduino side.

## ★ Power discipline (where bench builds fail)
Voltage is easy (servo 4.8–6 V); **current kills you.** Unloaded servo ~10 mA, but **loaded/stall ≥1 A with large startup spikes.** The Uno regulator / USB (~500 mA) can't source it → 5 V rail sags → **MCU brown-out RESET** (servo jitter, USB re-enumerates, External-mode link drops). **This is a power-integrity fault, NOT a code bug — rule it out before debugging the model.**

Rules:
1. Power servo/ESC from a **separate 5–6 V supply** with current headroom (≥2 A for servo+ESC). On the SparkFun Motor Driver Shield: **Motor Power = VS, Power Rail = VMOTOR**.
2. **Common ground is mandatory** — the actuator supply GND must tie to Arduino GND; the PWM is referenced to it. *Missing GND bridge = the classic silent shield-less failure.*
3. The Arduino pin (D9/D11) carries **signal only**, never actuator power.
4. **ESC BEC caution:** if the ESC has a built-in 5 V BEC, don't let it back-feed the Arduino 5 V rail while USB/another supply is connected (regulator fight) — leave its +5 lead off, signal + ground only.
5. **Never wire hot.** The ESC's own switch = a hardware secondary E-Stop. Match the supply voltage to the motor (a shield barrel jack passes raw voltage — a 15 V brick cooks 3–6 V motors).

## Timing conflict & indicators
- A **servo + NeoPixel (800 kHz) fight over the Uno timer** — comment out the Standard Servo Write blocks before running NeoPixel, or offload lights to a second MCU (Nano). Keep Uno **multitasking OFF** for timing-critical I/O.
- **Heartbeat LED = Pulse Generator AND E-Stop**, and a hardware **E-Stop** that forces actuators to neutral — safety, not garnish. *All robots need both.*
- **Multiport Switch = case statement** for behavior-indexed actuation (e.g. rudder-zone sound). Fold actuator/indicator spaghetti into labelled **Subsystems** (COMPLEX→SIMPLE).

## Worked example — rudder servo + safe E-stop (Arduino half)
```
Analog Input (A0, 0–1024) → Gain (1/5.7) → 0..180 ┐
                                                   Switch2: E-Stop(D2)>0 ? pass : Const 512
                                                   └→ (512/5.7 ≈ 90 = neutral)
Switch2 → Standard Servo Write (Pin 9)            ← rudder
Propeller: A1 → ÷5.7 → Switch3 (E-stop→512) → Standard Servo Write (Pin 11)  ← ESC; 512⇒90⇒stop
Heartbeat: Pulse Generator AND E-Stop → Digital Output (D3)
```
Verify: armed → servo tracks pot, prop spins; stopped → servo centers (~90), prop stops, LED dark. **If the Arduino resets when the motor moves → it's POWER, not the model** (see above).

## Habits
- An actuator is a load with a current profile, not an ideal output — size the supply for stall/inrush and budget it like any spec (see [[marine-sensor-modeling]] for the sensor-side analogue).
- Build/deploy via the MATLAB MCP per [[simulink-programmatic-editing]]; color-code ACT per [[simulink-color-coding]]; verify per [[development-method]]. Deploy gotcha: [[arduino-rtiostream-build-fix]].
- Place ACT in the deploy half of the [[robot-control-design-pattern]] (EITHER/OR with the twin).

Full background: vault `Lessons/Lab3 - Act Lab.md`. From MIT 2.017J ACT Lab (Tutorial 3).

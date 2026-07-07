---
name: marine-sensor-modeling
description: Use when selecting a sensor for a robot, adding any sensor to a Simulink/robot model, modeling a SENSE stage, reading a sensor datasheet/spec sheet, or budgeting measurement error in a control loop — i.e. whenever a real (non-ideal) sensor enters the design. Covers marine sensors (sonar, radar, lidar, GPS, INS, AIS, camera, depth/IMU) and general sensor non-idealities (range, resolution, accuracy, precision, noise, bias, drift, hysteresis, dead band, latency, sample rate). From MIT 2.017J Lecture 5.
---

# Marine Sensor Modeling

**v0.1 — grows as we learn more.** From MIT 2.017J *Fundamentals of Marine Sensors*. Use whenever a sensor enters the design (selection, modeling, or error-budgeting).

> [!important] The one rule
> **A sensor is not a wire.** Get its **spec sheet first**, then model its **real characteristics** in Simulink. A control loop tuned against an *ideal* sensor is tuned against a lie — range clipping, quantization, noise, bias/drift, lag, and update rate all change loop behavior.

## The procedure (datasheet → faithful model)
1. **Get & read the manufacturer Specification Sheet FIRST.** It is the source of truth for every parameter below. Never design against an assumed/ideal sensor. Note the part number + revision in the model TEXT header.
2. **Fill in the Sensor Card** (template below) — one per sensor. If the datasheet omits a field, mark it `?` and flag it as a design risk, don't silently assume ideal.
3. **Map each parameter to a Simulink block** (table below) and build the sensor sub-model: physical input → [transfer/offset] → [dynamic lag] → [dead band] → [hysteresis] → [saturation] → [quantizer] → [+ noise/bias/drift] → sampled output. Wrap it as a documented **masked subsystem** (one reusable block per sensor type; see [[simulink-modeling-best-practices]] COMPLEX→SIMPLE).
4. **Set the sample time to the sensor's native rate** (and add latency if specified). Each sensor runs at its own rate → the async **SENSE** loop (see [[course1-lecture3a-matlab-robotics]] / robot design pattern).
5. **Provide the inverse (engineering-units) path** the controller actually uses: if the sensor reads `output = m·x + b`, the read-back is `x = (output − b)/m`. Model both so units are explicit.
6. **Budget the error** against the control requirement: does worst-case (accuracy + resolution + drift + noise) still meet the loop's tolerance? If not, the sensor (or filtering/fusion) must change — decide *now*, not after tuning.

## ★ Parameter → Simulink block mapping (the core table)
| Datasheet parameter | What it does to the signal | Simulink construct |
|---|---|---|
| **Sensitivity (slope m) + Offset (b)** — `y = m·x + b` | scales/shifts the true value | **Gain** + **Bias**; invert for eng-units read-back |
| **Non-linear transfer / datasheet gives a CURVE** (e.g. inverse-law IR rangefinder) | true value maps non-linearly to output | **1-D Lookup Table** — Table data = points read off the datasheet curve, **breakpoints monotonic & equally-spaced**, **Cubic Spline** interp+extrap. *If the curve is non-monotonic (one output = two inputs, e.g. IR near-field fold-back), flag the ambiguity — model the usable monotonic span and note the dead zone.* |
| **ADC word length / engineering-units boundary** | integer ADC counts vs float-only blocks | **Data Type Conversion** — e.g. `uint16` (Arduino Analog Input, 0–1023) → **`single`** before any float-only block (Lookup Table, Template Matching). A `double` digital-twin source hides this until hardware. |
| **Range / Span** (min↔max, full-scale) | clips outside the measurable band | **Saturation** (set to output range) |
| **Resolution** (smallest detectable Δ, or ADC bits) | discretizes the output | **Quantizer** (interval = resolution) or **Data Type Conversion** to the ADC word length |
| **Precision** (random spread / noise) | adds zero-mean randomness | **Band-Limited White Noise** or **Random Number** → Sum (σ from datasheet) |
| **Accuracy / Bias** (constant error) | constant offset from truth | **Constant → Sum** (add bias term) |
| **Stability / Drift** (change over time) | slow wander of bias | slow **Ramp** or **random-walk** (integrated noise) added in |
| **Hysteresis** (path/history dependence) | output lags input direction | **Backlash** block (or Relay/Memory for switching) |
| **Dead Band** (no output over an input range) | flat zone near zero/transition | **Dead Zone** block |
| **Dynamic / Transient Response** (step→steady-state, time constant τ) | smooths fast changes | **Transfer Fcn** `1/(τs+1)` (1st-order) or 2nd-order. *If the datasheet gives a **settling time** t_s, not τ: for a 1st-order system t_s ≈ 4τ (98%), so τ ≈ t_s/4.* |
| **Sample rate / update rate** | output updates discretely | **Zero-Order Hold** / **Rate Transition** at the sensor rate |
| **Latency / transport delay** | output arrives late | **Transport Delay** / **Unit Delay** |
| **Analog vs digital output** | analog needs ADC; digital is direct | analog → quantizer/ADC path; digital → direct (freq/duty/level decode) |

*Minimum viable sensor model:* most loops care most about **range (Saturation) + resolution (Quantizer) + noise (Random) + rate (ZOH) + dynamic lag (Transfer Fcn)**. Add bias/drift/hysteresis/dead-band when the datasheet says they matter for your tolerance.

## Sensor Card (fill one per sensor)
```
SENSOR: <name>            Part #: <…>  Rev: <…>   Datasheet: <link/path>
Measures:  <phenomenon>            Type: analog|digital · passive|active · smart|standard
Input range / span:  <… to …>  (span …)        Output range / span: <…>
Sensitivity (m):  <…/unit>     Offset (b): <…>   → read-back x=(out−b)/m
Resolution:  <… (abs / %FS / bits)>            Dynamic range: <…>
Accuracy:  <±… %FS>     Precision/noise σ: <…>  Bias: <…>  Drift: <…/time>
Hysteresis:  <±%FS>     Dead band: <…>          Dynamic response τ: <…>
Sample/update rate:  <… Hz>    Latency: <…>     Excitation/power: <…>
Error budget vs loop tolerance:  <pass/fail + margin>
```

## Sensor selection — marine catalog (by SENSE engine)
Pick the modality from the environment, then model it as above.
- **Perception** *"what's around me?"* — **Sonar** (subsurface workhorse: depth-dependent, **weather-independent**), **Radar** (surface, 2.5D, **any weather**), **LIDAR** (high-detail short-range, **very weather-dependent**), **Computer Vision** (range+bearing+**ID**, above/below water, **lighting/turbidity-sensitive**, fastest-growing).
- **Localization** *"where am I?"* — **GPS** (foundation of nav, low-cost, weather-independent), **AIS** (other ships broadcast GPS+track), **INS** (GPS-free dead-reckoning for months: pitch/roll/yaw/heave/surge/sway), USBL, compass, inclinometer, depth.
- **Vehicle Status** *"how am I?"* — battery voltage, actuator force, joint position, thruster speed, bilge, internal temp/pressure.

Full background + parameter definitions: vault `Lessons/L5 - Fundamentals of Marine Sensors.md`.

## Habits
- **Spec sheet or it doesn't go in the model.** Unknown params = flagged design risk, never silent ideal.
- **One masked subsystem per sensor type**, parameterized from the Sensor Card variables (define once, reuse per instance) — keep params in the model workspace.
- **Color-code the SENSE region** (see [[simulink-color-coding]]) and place it in the Sense block of the [[course1-robot-design-pattern]].
- **Verify** the sensor model: feed a known ramp/step, confirm range-clip, quantization step, lag, and rate match the datasheet numbers (≈0 error vs hand calc). *Working ≠ verified.*
- **Then process & fuse it (the inverse):** this skill builds the *forward* map (truth→reading); cleaning/filtering/fusing those readings into trustworthy state for THINK is the sibling [[sensor-processing-and-fusion]]. This skill's error budget (σ) **sets the estimator's R** there.
- Related skills: [[simulink-modeling-best-practices]] (the modeling procedure), [[simulink-programmatic-editing]] (building it via the MATLAB MCP), [[development-method]] (the build loop).

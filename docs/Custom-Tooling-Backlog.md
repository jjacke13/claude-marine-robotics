---
type: resource
status: ongoing
tags:
  - resource
  - skills
  - backlog
created: 2026-05-30
---

# 🛠️ Custom Tooling Backlog — Skills & MCP to Build

> [!todo] The plan
> Across the **two Triton courses**, we **capture everything** — domain conventions, repeated workflows, gotchas, hard-won knowledge — so that by the end we can **build our own Claude Skills and/or MCP servers** for marine robotics. The off-the-shelf ecosystem has real gaps (see [[Agent-Skills-for-Marine-Robotics]]); we fill them.

## Capture convention
When a note holds material destined for a future skill/MCP, tag it **`#skill-fodder`** and note its target below. Claude watches for these during sessions and rolls them up here.

## Build targets (ranked)
1. **`moos-ivp` skill** — the biggest gap. Behaviors, `.moos`/`.bhv` file conventions, `pAntler` / `pHelmIvP`, mission patterns. *Nothing exists anywhere.* — MIT-native, **active** (MOOS-DAWG'26, Jul 2026); already ships a working **COLREGs behavior** `BHV_AvdColregs` → learn the IvP Helm first.
2. **ASV guidance skill** — line-of-sight / waypoint following, COLREGs basics, heading & speed control (tie to Simulink). — **lean on [Fossen MSS](https://github.com/cybergalactic/MSS)** (Simulink-native GNC + LOS, fills this as a *library*); our skill = how to drive it.
3. **NMEA / sensor-bus tool** — parse GPS/IMU/compass (NMEA 0183), serial conventions → skill or small MCP. — **cheapest high-leverage win:** thin skill wrapping mature [`pynmea2`](https://github.com/Knio/pynmea2) (GGA/RMC/VTG → state); no Claude tool exists.
4. **COLREGs reasoning skill** — encode the rule taxonomy (give-way / stand-on, Rules 13–17) + risk awareness; reference `BHV_AvdColregs` + the **CORALL** paper. *(Promoted — confirmed net-new in the ecosystem.)*
5. **Vessel bring-up skill** — RPi/Arduino bring-up, kill-switch & safety, telemetry to shore.
6. **Hardware-selection skill (GENERAL robot)** — ⏳ **build POST-COURSE** (decided 2026-06-05). A *decision framework* for choosing robot **compute + expansion boards** when designing a new robot — not facts, the *reasoning*. **Lead-owned** (`marine-robotics-professor`), invoked by controls (actuation boards) / perception (sensor HATs); the compute/board analogue of `marine-sensor-modeling`. Covers: requirements/CONOPS → **compute tier** (MCU = hard-real-time/deterministic pin-I/O/no-OS · **SBC** = Linux/heavy compute/**no hard-RT**/often **no analog in** · Jetson-NUC = GPU/ML; often multi-tier hindbrain+forebrain) → **expansion boards patch the compute's I/O gaps** (motor driver / **PCA9685 PWM** / **ADC HAT** / IMU-GPS / power-UPS / CAN-RS485) → **trade-study criteria** (bus type & count I²C/SPI/UART/PWM/analog, address & channel budget, logic level 3.3 vs 5 V, current/power, latency/determinism, **Simulink support-package availability = the toolchain gate**, form factor/stacking, cost, ecosystem) → a **decision flowchart + "Hardware Selection Card."** ★ North-star insight: *pick compute for the heavy lifting, bolt on boards to cover its I/O gaps, confirm the toolchain supports them.* **Worked example = Tutorial 5** (RPi can't pin-PWM / has no analog → PCA9685 pHAT for servos, +ADC HAT for pots). General scope, marine examples. Pairs with #7.
7. **Wiring-schematic generator (software / skill / program)** — ⏳ **build POST-COURSE** (requested 2026-06-05). Produce **clean, clear wiring/connection diagrams** so someone can physically connect **wires ↔ sensors ↔ boards ↔ compute**. Fills the **WIRING-image slot** of the [[robot-control-design-pattern]] (today hand-drawn/screenshotted, e.g. the Tutorial-3 Arduino schematic). **Inputs** = a connection list derived from the **Hardware Selection Cards (#6)** + the **Sensor Cards** (`marine-sensor-modeling`) + bus/power constraints (I²C addresses, logic levels, **common-ground / separate-supply** discipline from `simulink-rc-servo-esc-actuation`). **Output** = a clean **connection table + generated diagram**, flagging level/power/ground/bus-address mismatches. **Candidate approaches to evaluate:** **WireViz** (YAML→wiring-harness SVG — purpose-built for exactly this; likely core) · Graphviz / Mermaid / D2 (general) · Fritzing (breadboard/schematic) · KiCad (full EDA, heavy). Likely shape: a skill that emits WireViz YAML from a structured connection spec → renders SVG. Pairs with #6 (selection decides **what** boards; wiring decides **how** they connect).

> [!tip] Architectural north star (from the **"AI Captain"** paper, Ocean Eng. 2025)
> **Claude = conversational mission planning / replanning** on top of a **deterministic GNC + MOOS-IvP/COLREGs** layer, with **human-in-the-loop approval** before action. CORALL + the open [llm-guided-mission-planning](https://github.com/Muhayyuddin/llm-guided-mission-planning) repo show the LLM side is feasible/partly-open. This is the shape to build toward.

## Off-the-shelf to ADOPT now (rescan 2026-06-02 — edges our MATLAB core doesn't cover)
- **Firmware:** **platformio-mcp** (lean for Teensy 3.6 + multi-board) or **arduino-mcp-server** — Claude builds/flashes/serial-monitors directly. *Clearest net-new win.*
- **CAD:** **freecad-mcp** (neka-nat) — mechanical (hull mounts, brackets, enclosures); zero overlap with our stack.
- **Bring-up:** **mcp-remote-access** (SSH/UART → RPi) and **jetsonMCP** (Jetson sysadmin) during integration.
- **Digital twin (track):** **VRX 3.0** (Gazebo Harmonic + ROS2 Jazzy, has a MATLAB bridge) — only if we commit autonomy to ROS2.
- **Confirmed:** our **MATLAB MCP + Simulink Agentic Toolkit core is still best-in-class** for controls; nothing surpasses it. Gaps #1–4 still have **zero off-the-shelf Claude tooling** → build our own.

## Captured material (rolling)
_Grows as we go — link `#skill-fodder` notes here, grouped by target._
- **→ #6 (hardware-selection):** [[Lab5 - RPi Act Lab]] + the `simulink-rc-servo-esc-actuation` skill = the **worked example** (RPi has no pin-PWM / no analog → PCA9685 pHAT over I²C). The compute hierarchy (Arduino/Teensy → RPi → Jetson/NUC; hindbrain/midbrain/forebrain) lives in the L3a digest.
- **→ #7 (wiring generator):** the design-pattern WIRING slot ([[robot-control-design-pattern]]); the hand-drawn Tutorial-3 Arduino schematic is the kind of artifact to auto-generate; power/ground rules in `simulink-rc-servo-esc-actuation`.
- _(Note: the SENSE/THINK/ACT lab knowledge already graduated into shipped skills — see the Skills index.)_

Related: [[Agent-Skills-for-Marine-Robotics]] · [[Triton-Vessel]]

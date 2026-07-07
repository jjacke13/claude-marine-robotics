---
date: 2026-06-12
tags: [hardware, bom, usv, capstone]
---

# Hardware — The Boat and the Conversion

## The platform

**[Pro Boat® Horizon Harbor 30-Inch Tug Boat RTR](https://www.horizonhobby.com/product/horizon-harbor-30-tug-boat-rtr/PRB08036.html)** (PRB08036) — a 30-inch (76 cm) scale harbor tug, sold ready-to-run. Hence the project name: **Sea-Bridge-Tug**.

Stock equipment retained and reused:

| Stock part | Role in our build |
|---|---|
| 40 A ESC (installed) | Propeller drive — commanded by our PWM instead of the stock receiver |
| High-torque rudder servo (installed) | Steering — same |
| Single prop + rudder | The plant: differential-drive-style v/ω maps to throttle + rudder angle |
| 3S LiPo (EC3/IC3) | Propulsion power |

The stock 2.4 GHz radio gear was bypassed: control authority moved to the onboard computer (with a UDP-based manual override from a laptop ground station replacing the hand transmitter).

## The conversion (what the team added)

| Subsystem | Hardware |
|---|---|
| Compute | **Raspberry Pi 4B (4 GB)** — runs the Simulink-generated autonomy binary |
| PWM out | **SparkFun Pi Servo pHAT v2 (PCA9685, I²C 0x40)** — drives the stock ESC (ch 1) and rudder servo (ch 3); the Pi cannot generate servo PWM natively |
| Power distribution | goBILDA PDB (separate logic/actuator supplies, common ground) |
| GPS | **SparkFun LG290P** quad-band RTK GNSS (USB serial, NMEA; 0.7 m CEP autonomous) |
| Compass | **Honeywell HMC6343** tilt-compensated (I²C 0x19, 5 Hz) |
| Lidar | **Slamtec RPLIDAR C1** (USB; 360°, used as a ±90° front fan, 5 m cap in the mission config) |
| Camera | USB camera (V4L2; ArUco / color-blob pipelines) |
| Auxiliary | Bilge pump · nav lights L/R · LED bar · piezo buzzer · alive LED — all via spare pHAT channels |

## Integration lessons that came from this exact hardware

- **ESC arming:** the stock 40 A ESC requires neutral (1.5 ms / "90") at power-up before it accepts throttle — commands at boot are silently ignored. Every mission starts with a neutral arming window.
- **Shared I²C bus:** the pHAT (0x40) and compass (0x19) share bus 1; under multitasking code generation the 100 Hz pHAT writes preempted the compass's non-atomic read → compass returned zeros. Fix: single-tasking codegen.
- **One serial reader only:** never instantiate the GPS driver twice — two readers on `/dev/ttyACM0` split the NMEA byte stream and corrupt both.
- **Rudder authority:** the physical rudder stalls well before the servo's mechanical range; steering commands are clamped (~±35°) and the steering loop tuned so it operates proportionally instead of rail-to-rail.

See the [[../Projects/AI-Agent Toolchain — USV Case Study|case study]] for how each of these was found.

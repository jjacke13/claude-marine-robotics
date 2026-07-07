---
name: sensor-processing-and-fusion
description: Use when raw or calibrated readings from real (non-ideal) sensors must be cleaned and combined into one trustworthy state estimate for a robot's decision layer — filtering noise, rejecting spikes/outliers/multipath, handling dropouts and stale data, aligning multi-rate streams, fusing sensors (IMU+GPS, IR+sonar) into state, or attaching a trust/validity signal. Covers smoothing-vs-lag, median/innovation gating, complementary vs Kalman/EKF, dead-reckoning through dropout, KF Q/R tuning, and the clean-state bus to THINK. SENSE-side sibling of marine-sensor-modeling (which builds the forward non-ideal sensor model); this is the inverse — processing the data, not modeling the sensor.
---

# Sensor Processing & Fusion

**v0.1 — grows as we learn.** The SENSE-side companion to [[marine-sensor-modeling]]. Turn raw/calibrated, non-ideal readings into **one clean, trustworthy state estimate** for THINK.

> [!important] The one rule
> **THINK never sees raw sensor noise.** SENSE owns raw→clean; the **estimator absorbs every non-ideality** so THINK consumes a single clean *state* interface. Swap a sensor → retune *here*; mission logic never changes (the same separation-of-concerns dividend as a clean actuator interface).

## ★ Scope boundary (no overlap with `marine-sensor-modeling`)
The two skills are **inverse maps across the same parameter list** — keep work on the correct side:
- **`marine-sensor-modeling` = FORWARD map `truth → reading`.** *Injects* non-idealities (saturation, quantization, noise, bias, drift, hysteresis, lag, rate) to **simulate** the sensor; owns the spec sheet, the Sensor Card, the transfer curve + its eng-units calibration. Question it answers: *"what would this sensor output given truth?"*
- **THIS skill = INVERSE map `reading → estimate`.** *Mitigates* those non-idealities and *fuses* sensors into state. **Start from a calibrated-but-noisy stream** (modeling already gave you engineering units — do NOT re-derive transfer models here). Question it answers: *"given these readings, what's the true state, and how much do I trust it?"*
- One-line test: *"what would it output?"* → modeling. *"what's true and how sure am I?"* → here. Every non-ideality the model **adds**, processing has a matching step that **counters** (or budgets) it.

## Per-sensor conditioning — the inverse table (counter each non-ideality)
| Non-ideality (from datasheet/model) | Counter in processing | Simulink / MATLAB |
|---|---|---|
| **Spikes / single-sample dropouts** | **Median filter** (3–5 taps) — kills outliers with almost no lag (a *mean* smears them) | `Median Filter` / MATLAB Fcn `median` |
| **Random noise (σ)** | **Low-pass**: moving-average or 1st-order IIR — the **lag-vs-noise knob** | Discrete FIR / `1/(τs+1)`, `lowpass`. ⚠ Keep light on safety-critical (obstacle) streams — an over-smoothed range **out-runs the reaction distance** |
| **Outliers / multipath (wild wrong values)** | **Median-filter first, then gate**: reject `|z − ẑ| > N·σ` vs the recent track (innovation gate); range-gate to the sensor span | Relational + Switch / MATLAB Fcn |
| **Dropout / bad fix** (GPS near structures) | **Validity flag** + **hold-last-good with age**; coast on dead-reckoning, don't feed garbage | fix-quality / HDOP test → flag; ZOH + age counter |
| **Drift** (IMU/INS) | **Bound it by fusing an absolute reference** (GPS/compass) — you do NOT low-pass drift out | → fusion below |
| **Hysteresis** | ⚠ **Largely irreducible** — true information loss, *not* invertible like noise. Mitigate by approaching from one direction / dead-band awareness; otherwise **budget it as residual error** (fold it into R) | accept + budget (it's *modeled* as `Backlash` in [[marine-sensor-modeling]]) |
| **Multi-rate / latency** | **Timestamp every measurement; align to a common instant before fusing.** Only align streams you actually *fuse together*; **hold** the slow absolute sensor between fixes (interpolate only to hit a specific past instant). Never fuse mismatched stamps | `Rate Transition` + a timestamped measurement bus |

*Slow, non-safety **status** signals (battery V, temperature) → light low-pass only; no fusion — carry them in the same trust bus.*

## Fusion / estimation — pick the estimator
- **One sensor, just noisy** → filter only (above). No fusion needed.
- **Fast-but-drifting + slow-but-absolute** (IMU+GPS, gyro+compass) → **complementary filter** (HPF the fast signal, LPF the absolute one) — cheap, Simulink-native, **start here**; upgrade to **Kalman/EKF** when you need principled covariance or nonlinearity. **Predict** on the fast sensor, **correct** on the absolute one; during dropout **dead-reckon and let covariance grow**.
- **Redundant same-quantity** (IR+sonar where ranges overlap, twin depth sensors) → **inverse-variance weighted average** where both valid; **voting / median** to drop the disagreer.
- **Tracking moving objects** (other vessels, buoys) → KF/EKF track with innovation gating; graduate to a dedicated tracker (Sensor Fusion & Tracking Toolbox) only if data-association gets hard.

**⚠ Angles wrap** — fuse heading/bearing on the **wrapped difference** `wrapToPi(absolute − estimate)`, never by raw averaging: `179°` and `−179°` average to `0°`, not `180°`. Bites *every* gyro+compass / IMU heading fuse — the canonical case above.

**KF tuning (the concrete recipe):**
- **R (measurement noise) = the sensor's variance σ²**, taken straight from the datasheet / Sensor Card — *this is where `marine-sensor-modeling`'s error budget feeds in.* On a gated/suspect return, **inflate R** (×~10–100, or skip that single update) rather than hard-rejecting — keep the partial information.
- **Q (process noise) = how much the true state can change between steps** (maneuver / disturbance uncertainty). **Tune the Q/R ratio, not absolutes:** bigger Q → trust measurements (snappier, noisier); smaller Q → trust the model (smoother, laggier).
- **Scope call:** hand-built **complementary** filter first; move to a **KF block / `insfilter*`** only when drift or covariance bookkeeping actually demands it. Have both in your pocket.

## The trust/health bus = the SENSE→THINK contract
Every state signal into THINK is a **bus, not a bare number**: **`{ value, validity flag, variance/covariance, timestamp(age) }`**. THINK reads variance/age to set aggressiveness (e.g. slow down as position covariance grows during GPS dropout); a **staleness watchdog** flags any stream that stops updating → triggers a failsafe behavior. This bus is what keeps THINK clean of sensor quirks. (The E-stop/safety gate still lives in THINK — see [[simulink-behavior-arbitration-autonomy]].)

## Rates & placement
Lives entirely in the **SENSE** block of the [[course1-robot-design-pattern]], downstream of the sensor models/drivers, upstream of THINK. Condition at each sensor's native rate, run the estimator on the **fastest clock**, then **down-sample to THINK's rate** via `Rate Transition`. THINK receives **one fixed-rate clean state bus** — never raw streams.

## Common mistakes
- Smoothing a safety-critical obstacle range so hard it **lags past the reaction distance** (smooth ≠ safe).
- A **mean** filter for spikes (use a **median** — one outlier wrecks a mean).
- Fusing measurements with **mismatched timestamps** (align first).
- Trying to **low-pass out drift** (bound it with an absolute reference) or to **invert hysteresis** (largely can't — budget it).
- **Hard-rejecting** a gated KF return instead of **inflating R** (throws away partial info).
- Passing THINK a **bare number** with no validity/variance → it can't know when to distrust the estimate.

## Habits / cross-refs
- Forward model + the error budget that *sets R* → [[marine-sensor-modeling]]. Estimator math (KF / complementary, state cascades) → controls-engineer lane + [[simulink-modeling-best-practices]]. Build via [[simulink-programmatic-editing]]; color/place SENSE per [[simulink-color-coding]] + the design pattern.
- **Verify** per [[development-method]]: feed known truth through the twin's **forward sensor model** (the sibling skill), then confirm this pipeline **recovers truth within the error budget** and that validity/age behave on injected dropouts. *Working ≠ verified.*

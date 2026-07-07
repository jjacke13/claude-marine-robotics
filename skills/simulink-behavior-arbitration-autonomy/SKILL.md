---
name: simulink-behavior-arbitration-autonomy
description: Use when building the THINK stage of a robot/USV autonomy model in Simulink — composing behaviors into an arbiter, selecting missions with a Stateflow FSM, or wiring Pure Pursuit (controllerPurePursuit) + Vector Field Histogram (controllerVFH) path-following-with-obstacle-avoidance. Triggers — "behavior arbiter", "mission state machine", "go-to-waypoint vs go-home", "pure pursuit", "VFH obstacle avoidance", "blend/merge heading commands", "E-stop behavior", "subsumption". From MIT 2.017J Think Lab (Tutorial 4).
---

# Simulink Behavior Arbitration & Autonomy (THINK)

**v0.1 — grows as we learn.** THINK is the most important robot-design stage (2.017 doctrine). Two layers: a **strategic Stateflow FSM** picks the active mission (which waypoint list), and a **tactical subsystem** moves the robot with **Pure Pursuit + VFH** merged by a small **arbiter**. Few reusable behaviors → many missions (Brooks subsumption ≈ MOOS-IvP IvP-Helm). *(Derived from the verified Tutorial-4 model; not yet subagent-pressure-tested.)*

## Architecture (build in this order)
1. **Plant + Sense first** (digital twin): Differential Drive Inverse Kinematics + Simulation (`mobileRoboticsLib`), Lidar Sensor + Robot Visualizer against an `occupancyMap`. Verify the robot moves with a placeholder `[V;w]` constant **before** adding brains.
2. **Tactical subsystem** `vRef = f(pose, waypoints, ranges, E-Stop)`:
   - **`controllerPurePursuit`** (Pure Pursuit block): pose + waypoints → `v`, `w`, `targetDir`. Key params: `DesiredLinearVelocity`, `LookaheadDistance` (small = tight/oscillates, large = wide turns), `MaxCurvature`.
   - **`controllerVFH`** (Vector Field Histogram): ranges + scanAngles + targetDir → `steerDir` (**NaN if boxed in**). Params: `NumAngularSectors`, `DistanceLimits`, `HistogramThresholds`, `RobotRadius`, `SafetyDistance`, `MinTurningRadius`, and the Target/Current/Previous direction weights (the "brain-wave" poll).
   - **Arbiter:** pass `v` **straight through** (speed unchanged — real helms steer with the rudder, not the throttle). Select heading with a Switch: if `(|targetDir − steerDir| ≤ tol) OR isnan(steerDir)` → use **Pure-Pursuit `w`** (path-follow); else → **`SteeringGain·steerDir`** (avoidance overrides). Output `[v; w]`. **ALWAYS include the `isnan(steerDir)` branch** or a boxed-in robot sends NaN heading → plant blows up.
   - **E-Stop gate** at the top: a Switch on `E-Stop > 0` forces `v = 0` (or a safe behavior), independent of the stack, always wins.
3. **Strategic Stateflow `Chart`** (mission selector): states = missions, each `entry:` sets the active waypoint array; transitions on operator/condition signals (e.g. `[GoHome==1]` / `[GoHome==0]`). Single output `ChosenWaypoints` → tactical subsystem ⇒ **all mission waypoint arrays must share dimensions (N×2)**.

## Tuning / failure modes
- **Arbiter thrash** (oscillating follow↔avoid near shorelines): widen `tol` or lower `SteeringGain`.
- **VFH NaN** (no admissible heading / boxed-in): the arbiter MUST fall back to path-follow; never let NaN reach the plant.
- **★ The `== NaN` NaN-detector bug (real, subtle):** a `Compare To Constant (== NaN)` block is **always false** (IEEE `NaN==NaN` = false), so a boxed-in VFH NaN passes straight through `SteeringGain·NaN` → NaN angular velocity → NaN pose → lidar **"Expected pose non-NaN"** crash. **Detect NaN with a Relational Operator `steerDir ~= steerDir`** (true *iff* NaN) or a MATLAB-Function `isnan`. Stock Tutorial-4 hides this — its open course never boxes-in VFH, so the broken compare never fires; **add obstacles and it crashes.** This is the #1 thing to fix before any obstacle-rich mission.
- **Front-only lidar fan** (e.g. ±90°) → no rear sensing; watch tight turns / reverse.
- **Visualizer robotRadius ≠ VFH RobotRadius** → trust the planner radius for clearance, not the drawn robot.
- **★ Global avoidance vs the orbit (real, caught in capstone):** if you promote VFH to a **global layer** (every behavior proposes `(v,w,targetDir)` → one shared VFH+arbiter so route/return-home/orbit are all protected), you MUST **exempt the loiter/orbit behavior** — the orbited buoy is itself a stamped obstacle, so VFH fights GoAround (orbit pulls IN / VFH pushes OUT → spirals/cusps, mission never completes). Gate it: `orbitActive = (mode==orbit) & (GoHome==0)` → a Switch takes the orbit controller's **RAW `(v,w)`** during an orbit, else the VFH-arbitrated command. **Avoidance is a layer over the GO-BETWEEN behaviors (waypoint-follow transit + return-home), NOT the orbit.** (Same spirit as never path-following to a waypoint *on* an obstacle.) Put the avoidance layer at the commanded-output boundary, like the E-Stop gate — but orbit-exempt.

## ★ Worked example — the verified Tutorial-4 arbiter
- **Pure Pursuit:** `DesiredLinearVelocity=1.5`, `LookaheadDistance=0.5`, `MaxCurvature=1.5`.
- **VFH:** 36 sectors, `DistanceLimits=[0.05 10]`, `HistogramThresholds=[5 10]`, `RobotRadius=SafetyDistance=L(0.5)`, `MinTurningRadius=0.25`, weights Target=5 / Current=2 / Previous=2.
- **Arbiter:** `tol=0.1` rad, `SteeringGain=0.5`, E-Stop → `v=0`.
- **Stateflow:** `GoToWaypoint` (`entry: ChosenWaypoints=Waypoints`) ⇄`[GoHome]`⇄ `GoHome` (`entry: ChosenWaypoints=HomeWayPoint`).

## ★ Pattern — round-the-mark (pass an object at ≥ d metres)
To make the ship **pass each buoy/obstacle keeping ≥ d** (verified working, mission2):
1. Buoys = small **disc obstacles** stamped into a **separate copy of the world** (never edit the shared `map2` — `mapMission2 = copy(map2)` + `setOccupancy(disc,1)`; repoint that model's `mapName`).
2. Mission waypoints are **offset "pass points" in free water beside each buoy — NOT the buoy centres.** (A waypoint *on* a buoy cell makes Pure-Pursuit seek what VFH must avoid → boxed-in NaN → crash; see the `==NaN` bug above.)
3. VFH `RobotRadius + SafetyDistance ≥ d` enforces the floor as the ship rounds the mark.
4. **Tune the offset against the REAL diff-drive plant**, not a kinematic proxy — the Simulink diff-drive rounds ~2–3 m *wider* than an ideal unicycle. Verify the **logged** closest-approach, not the planned geometry.
- *Loiter (full orbit) is different:* a waypoint ring CAN'T force an orbit when the controller out-runs it (at 1.5 m/s + 0.5 m lookahead Pure-Pursuit slices through a tight circle) — a true loiter needs a **feedback orbit controller** (hold range≈r + tangential heading), speed-independent.

## MOOS-IvP / capstone mapping
FSM = IvP-Helm **mode logic**; Pure Pursuit = **Waypoint** behavior; VFH = **AvoidObstacles**; the VFH histogram + arbiter = **IvP multi-objective utility fusion** (argmax of summed behavior preferences). Grow it with station-keep / shore-follow / COLREGs-avoid behaviors and a real GNC plant.

Build/inspect via the MATLAB MCP per [[simulink-programmatic-editing]] (read-only `get_param` on live models; never reuse model-constant names). World setup → [[real-image-to-occupancy-world]]. Full background: vault `Lessons/Lab4 - Think Lab.md`. From MIT 2.017J Think Lab (Tutorial 4).

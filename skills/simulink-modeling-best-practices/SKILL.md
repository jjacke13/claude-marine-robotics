---
name: simulink-modeling-best-practices
description: Best practices for building Simulink models from equations — the canonical procedure for modeling dynamic systems (difference & differential equations; discrete & continuous; linear & nonlinear; single or multi-DOF), the discrete PI-controller / closed-loop pattern, sample-time & solver-step pitfalls, plus parameterization, simplicity, and verification habits. Use when modeling a dynamic system, building a plant / controller / estimator, translating equations into a Simulink model, debugging a graded/reference signal, or laying out a robot-control model (Sense-Think-Act / digital-twin-vs-robot-code).
---

# Simulink Modeling Best-Practices

Distilled from the MIT/Triton course work. **v0.4 — grows as we learn more** (raw source: vault `Resources/Modeling-Best-Practices.md`). Apply whenever you translate equations into a Simulink model or build any dynamic system.

## Robot-system model layout (2.017 design pattern)
For a *robot-control* model (not just one equation), the **whole model = a Workspace**, organized:
- **TEXT** doc header (what / who / when / revision) + an embedded **WIRING** diagram image (travels with the model).
- **DIGITAL TWIN** (laptop sim) **and** **ROBOT CODE** (deploy to hardware) — each laid out **Sense → Think → Act**; run **EITHER/OR** (comment out the half you're not running). Identical STA structure ports between them.
- **THINK = behaviors → Arbiter** (a few reusable behaviors, arbitrated → complex missions; the FSM / IvP-Helm model). **ACT** = actuators (rudder / prop / lights…). **SENSE** = sensors (sim sliders/knobs ↔ real Arduino I/O).
- **EXPERIMENTAL CODE** scratch area.
- Wrap each region in a color-coded **Area** box; principle: refactor **COMPLEX → SIMPLE** (encapsulate tangled logic into one documented block). → full write-up: vault `Concepts/robot-control-design-pattern.md`.

## The modeling procedure (discrete *and* continuous)
Same 6 steps for difference equations (discrete; memory = delay `z⁻¹`) and differential equations (continuous; memory = integrator `1/s`). The memory element is the *only* difference.

1. **Rearrange** — isolate the most-recent state (discrete) / highest-order derivative (continuous) on the LHS; everything else is the RHS.
2. **Count the memory blocks** — *per state*: # integrators = that state's **highest-order derivative** (continuous); # delays = its distinct delayed terms (discrete). nth-order ⇒ **n blocks chained**.
3. **Add the delays / integrators and label their signals** with stubs — identify every state *before* wiring.
4. **Construct the RHS** of each equation (sums / gains / constants… or **any function** ⇒ nonlinear is just a different RHS, e.g. a `MATLAB Function` block).
5. **Connect the remaining signals to finish the equality** — wire each RHS output back to its memory block's input (closes the loop).
6. **Set sample times (discrete) and all initial conditions.**

For a **system**, repeat steps 2–5 once per state.

## Multi-DOF & nonlinear
- **Multi-DOF:** one integrator/delay-chain per state, coupled through the RHS (e.g. Newton's 2nd law `m·z̈ = ΣF`, `I·θ̈ = ΣM`). Reuse repeated structure via **masked subsystems** (same block, different params per instance, e.g. front vs rear suspension).
- **Nonlinear:** the RHS is just a nonlinear function. Exploit the **Integrator block's own options** — *external reset*, *output limits / saturation* (hard stops), and the *state port*. Read a state via its **state port** (previous step) to **avoid algebraic loops**; use a **Hit Crossing** block for threshold events (stick-slip, hard stops).

## Discrete controllers & closed loops (PI pattern)
- **Controller progression:** bang-bang (right average, oscillates) → **P** `u=Kp·e` (smooth, but **steady-state offset**) → **PI** add `Ki∫e` (**integral kills the offset** → reaches setpoint). The integral term is *why* PI beats P.
- **Discrete PI** (`y[k]=Kp·e[k] + yi[k]`, `yi[k]=Ki·Ts·e[k]+yi[k−1]`): error = Subtract; branch `e` to **both** the `Kp` gain and the `Ki·Ts` gain; integral = `Ki·Ts`→Sum→**Unit Delay**→back to Sum (the accumulator); combine `yp+yi`→**plant input**; close the loop plant-output→error. Final: Unit Delay **Sample time = Ts**, **IC = 0**.
- **Plant + controller = mixed-rate:** continuous plant (`1/s`) + discrete controller (delays @ `Ts`). Watch the sample-time/solver interaction below.
- **Verify by the payoff:** P parks *below* setpoint; PI converges *to* it (≈0 steady-state error). Log the plant output and confirm.

## Sample time & solver pitfalls
- **Sample time + IC is the LAST step** — build the structure, then set each Unit Delay's rate and IC.
- **A Unit Delay left at default `-1` (inherited) off a continuous source inherits the solver's auto step `(t_stop−t_start)/50`, NOT your `Ts`.** A discrete integrator can silently run at the solver rate.
- **The discrete integral is rate-sensitive:** `yi = Ki·Ts·Σe[k]`, `Σe ~ t/Δ` → scales `~1/Δ` with the *actual* tick `Δ`. Keep the gain's `Ts` consistent with the delay's sample time.
- **Debugging a graded/reference signal:** match the reference's block config *at that task's stage* — don't jump ahead (a reference `y_ans` is generated with the params the lesson expects right then). Inspect the checker's bounds (`DialogParameters`/`maskInitFcn`) instead of guessing; Onramp "Signal Assessment" grades against a **band**, not an exact curve.
- **General rule:** read the *resolved* (`CompiledSampleTime`) rate, not just the dialog value, before trusting a discrete result.

## State cascades & mode-switching (continuous)
- **State cascade — chain integrators for derived states.** A signal and its integral are both states: `a →[∫]→ v →[∫]→ h` (acceleration→velocity→height). Branch one state into the next integrator; each needs its own **initial condition**. (Falcon dive: velocity model + a height integrator so a height threshold can drive logic.)
- **Mode-switching / piecewise parameters — use a Switch.** When a coefficient changes based on a condition (`if cond: P=A else P=B`), feed two **Constants** into a **Switch** and route the output where the parameter is used. Map the pseudocode carefully: the Switch passes its **first data port when the criterion is TRUE** (e.g. `Criteria: u2 >= Threshold`), the third port when false; the **control** signal goes to the middle port. (Falcon: `h≥15` → Low-Drag constant, else High-Drag → Product.)
- This is exactly why a runtime-variable coefficient should be a **Constant→(Switch)→Product**, not a baked-in Gain (see foresight habit below). Verify each mode by its own analytic terminal/steady value, then sweep parameters to characterize.

## Habits (every model)
- **Verify against the spec** — log the signal(s), compare to the analytical/expected result (aim for ≈0 error), then sanity-check with a plot. *Working ≠ verified.*
- **Parameterize** — variables/expressions in parameter fields (define once, derive everywhere); keep params & ICs in the **model workspace** (loaded from a data `.m`) to protect them and keep the base workspace clean.
- **Simplest equivalent** — reach for the one-block / built-in solution over a hand-assembled combo.
- **Color-code by role** for legibility → use the `simulink-color-coding` skill.
- **Keep it clean** — remove dangling stubs/clutter; label every state.

## Reference examples
- Discrete: car position `x[k]=x[k−1]+v·Tₛ` (`x[0]=5`); system `x[k]=x[k−1]+u[k]−u[k−1]`, `u[k]=sin[k]`.
- Continuous: Newton cooling `Ṫ=−r(T−T₀)` (`T(0)=320`); 2nd-order RLC `V̈=−V̇/(RC)−V/(LC)` → 2 chained integrators.
- Multi-DOF / nonlinear (Simulink docs): `sldemo_suspn` (half-car suspension), `sldemo_hardstop` (friction + hard stops).
- Closed-loop control: discrete PI thermostat — continuous House plant + discrete PI controller; `meas_temp → setpoint` with ≈0 steady-state error.
- Nonlinear + cascade + mode-switch: peregrine falcon dive — `m·v̇ = ½ρCₐA·v² − mg` (nonlinear drag), a height integrator (`v→∫→h`), and a Switch on `h≥15` selecting Low/High drag coefficients (wings open → decelerate). Verified vs the two analytic terminal velocities.

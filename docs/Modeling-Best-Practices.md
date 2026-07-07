---
type: resource
status: ongoing
tags:
  - resource
  - best-practices
  - skill-fodder
created: 2026-05-30
---

# 🧠 Modeling Best-Practices — Heuristic Collection

> [!todo] Why this exists
> A running collection of **good-practice heuristics** picked up from the courses. Any single one is too small to be a skill — but **accumulated into a set, they become one** (now built as the `simulink-modeling-best-practices` skill, **v0.1** — this note stays the growing *source*, re-distilled into the skill periodically). Add to it whenever a lesson states a "good practice / rule of thumb." → [[Custom-Tooling-Backlog]]

## Dynamic systems — modeling procedure (discrete *and* continuous)
**The Onramp's canonical 6-step template.** Same shape for **difference equations (discrete)** and **differential equations (continuous)** — only the *memory element* changes: a **delay `z⁻¹`** (discrete) ↔ an **integrator `1/s`** (continuous). Works for single equations *or* systems, linear *or* nonlinear (only step 4 changes).

1. **Rearrange** so the **most-recent state** (discrete) / **highest-order derivative** (continuous) is alone on the LHS, the rest on the RHS.
2. **Count the memory blocks** — **per state**: # integrators = that state's **highest-order derivative** (continuous); # delays = its distinct delayed terms (discrete). *nth-order state ⇒ n blocks **chained**.*
3. **Add the delays / integrators and label their signals** with stubs — identify every state *before* wiring.
4. **Construct the RHS** of each equation (sums / gains / constants… or **any function** ⇒ nonlinear is just a different RHS, e.g. a `MATLAB Function` block).
5. **Connect the remaining signals to finish the equality** — wire each RHS output back to its memory block's input (closes the loop).
6. **Set sample times (discrete) and all initial conditions.**

For a *system*, repeat steps 2–5 once per state.

*Examples (Onramp):* discrete car `x[k]=x[k−1]+v·Tₛ`, `x[0]=5`; discrete system `x[k]=x[k−1]+u[k]−u[k−1]`, `u[k]=sin[k]` (2 delays, Sum `+ + −`); continuous Newton cooling `Ṫ=−r(T−T₀)`, `T(0)=320`; 2nd-order RLC `V̈=−V̇/(RC)−V/(LC)` → **2 chained integrators**.

**Broader scope** — the same procedure also handles:
- **Multi-DOF systems** — coupled ODEs / difference equations; one integrator-/delay-chain **per state**. *Ex: half-car suspension.*
- **Nonlinear systems** — the RHS is just a nonlinear function (saturation, friction / hard-stops, lookup, `MATLAB Function`…). *Ex: friction model with hard stops.*

Both ship as Simulink documentation examples — good templates for the ASV's plant/dynamics models. *(Flagged by the user as skill-fodder.)*

### Patterns from the doc examples
**Multi-DOF — half-car suspension** ([`sldemo_suspn`](https://www.mathworks.com/help/releases/R2026a/simulink/slref/automotive-suspension.html)): 4 states (bounce `z, ż`; pitch `θ, θ̇`) from 2 coupled 2nd-order ODEs.
- **n-th-order ODE → n chained integrators** (`z̈ → ∫ → ż → ∫ → z`); one chain per DOF, coupled through the force/moment equations (Newton's 2nd law: `m·z̈ = ΣF`, `I·θ̈ = ΣM`).
- **Reuse via masked subsystems** — one suspension subsystem, different params per instance (front `Kf,Cf,−Lf` vs rear `Kr,Cr,Lr`).
- Keep **parameters & ICs in the model workspace** (loaded from a data `.m`) — protects them from accidental edits, keeps the base workspace clean.

**Nonlinear — friction + hard stops** ([`sldemo_hardstop`](https://www.mathworks.com/help/releases/R2026a/simulink/slref/friction-model-with-hard-stops.html)): mass-spring-damper with stick-slip friction + position limits.
- Exploit the **Integrator block's own options**: **external reset** (zero the velocity at a hard stop), **output limits / saturation** (the hard stop, exposed via a limit-hit output port), and the **state port**.
- **Avoid algebraic loops** — read a state via the Integrator **state port** (previous major-step value) when feedback needs the current state (here, detecting `v = 0`).
- **Stick-slip** = switch the friction coefficient (static ↔ kinetic) at `v = 0`; a **Hit Crossing** block detects the threshold crossings.

## Parameters
- **Define once, derive everywhere.** Put workspace variables / expressions in parameter fields so a value lives in one place and is shared across blocks. → [[simulink-parameter-expressions]]

## Simplicity
- **Reach for the one-block / built-in solution.** A purpose-built block or a parameter tweak usually beats a hand-assembled combo. → [[seek-the-simplest-equivalent]]

## Sample times / multirate
- **Setting sample time + IC is the LAST step (step 6).** Build the difference-equation structure first; set each Unit Delay's **Sample time** and **Initial condition** at the end. Discrete controller → Unit Delay runs at the controller period (e.g. `Ts`); IC = the accumulator's starting value (0 for a fresh integral).
- **A Unit Delay left at the default `-1` (inherited) resolves to whatever rate Simulink picks** — fed off a *continuous* source it inherits the **solver's auto step `(t_stop−t_start)/50`** (e.g. `10/50 = 0.2`), NOT your intended `Ts`. So an "inherited" discrete integrator can silently run at the solver rate.
- **The discrete integral total is rate-sensitive:** `yi = Ki·Ts·Σe[k]`, and `Σe` has `t/Δ` terms → the sum scales ~`1/Δ` with the *actual* update step `Δ`. If the gain says `Ki·Ts` but the delay ticks at a different `Δ`, the integral is mis-scaled. Keep gain-`Ts` and delay-rate consistent.
- **Debugging a graded/reference signal: match the reference's configuration *at that task's stage*, don't jump ahead.** A reference `y_ans` is generated with the block params the lesson expects *right then*. (Onramp PI project: the integral-verification task generates `y_ans` with the Unit Delay still at the *inherited* `0.2` rate; the proper `Ts` is set only in the final step. Forcing `Ts` early made `yi` diverge from `y_ans`.) → links to the *Solver — step size* section: `Δ ⇐ stop/50`.
- **Onramp "Signal Assessment" grades against a BAND, not an exact curve** (`y_ans_lower=0`, `y_ans_upper=y_ans`, tol `range`). To read the real pass condition, inspect the block's `DialogParameters` / `maskInitFcn` boundaries rather than guessing.

## Control systems — discrete PI controller (worked pattern)
First closed-loop controller (thermostat project) — the template for the ASV's heading/speed loops.
- **Progression:** bang-bang (right average, big oscillation) → **P** `u=Kp·e` (smooth, but **steady-state offset** — parks short of setpoint) → **PI** add `Ki∫e` (**integral kills the offset**, reaches setpoint). The integral term is *why* PI beats P.
- **Discrete PI structure** (`y[k]=yp[k]+yi[k]`, `yp=Kp·e[k]`, `yi[k]=Ki·Ts·e[k]+yi[k−1]`):
  1. `e[k] = setpoint − measured` (Subtract); branch `e` to **both** the P-gain (`Kp`) and the I-gain (`Ki·Ts`).
  2. **Integral = discrete accumulator** = `Ki·Ts` gain → **Sum** → **Unit Delay** (`z⁻¹`) feeding its output `yi[k−1]` back into the Sum. (The `x[k]=x[k−1]+…` template.)
  3. **Combine** `y[k] = yp[k] + yi[k]` (Sum) → drive the **plant** input.
  4. Close the feedback: plant output (measured) → back to the error.
  5. Final step: Unit Delay **Sample time = Ts**, **IC = 0**.
- **Plant + controller in one diagram is mixed-rate:** continuous plant (integrator `1/s`) + discrete controller (delays @ `Ts`). Mind the [[#Solver — simulation time & step size|sample-time/solver]] interaction.
- **Verify by the payoff, not just "it runs":** P-only settles *below* setpoint (offset); PI converges *to* setpoint (≈0 steady-state error). Log the plant output and confirm it reaches the setpoint.

## Solver — simulation time & step size
Simulink runs by **numerically solving** the model's dynamic equations; the **auto-solver** picks a good method for the system (discrete/continuous, fast/slow) — but **you** must set two things it can't infer:
- **Stop Time** (Simulation tab, by the Run button) — run *long enough to capture the behavior of interest*. Slow dynamics → longer; fast dynamics → shorter. *(Ex: a double mass-spring-damper needs Stop Time ≈20 to see the slow decay envelope.)*
- **Step size** — controls smoothness/accuracy; too coarse → a **jagged response** that's a sampling *artifact*, not real dynamics. Fix by shortening Stop Time **or** setting a smaller step manually.

### Picking a solver (from *Compare Solvers*)
- **Has continuous states?** Simulink auto-switches: **discrete solver** if no continuous states, else a **continuous solver** (numerical integration; handles mixed continuous+discrete).
- **Fixed-step vs variable-step:**
  - **Variable-step** — adapts step to the dynamics (small when states change fast, large when slow). **Default for pure simulation**; can cut sim time a lot. Adds per-step overhead.
  - **Fixed-step** — constant step. **Required for code generation / real-time** (a variable step can't map to a real-time clock). Smaller step = more accuracy, slower.
- **Explicit vs implicit:** explicit (`ẋ=f(x)`) is cheaper, good for **nonstiff**. **Stiff** system (fast *and* slow dynamics together) → use an **implicit** solver (more stable, costs a Jacobian).
- **Rule of thumb:** decide continuous-vs-discrete first → for codegen pick **fixed-step** → for sim-only prefer **variable-step** → if stiff, go **implicit**.

### Step-size knobs
- **Variable-step → Max step size** (`auto`): the largest step allowed. `auto` = `min` of several caps: smallest discrete sample time, **⅓ of any periodic signal's period**, and `h_max = (t_stop − t_start)/50` (the **≥50-steps** rule; capped at 0.2 s for infinite stop time). So 10 s ⇒ ≤0.2 s/step, 4 s ⇒ ≤0.08 s/step. **Reduce it** for long runs, known periods (set ≈¼·period), or suspected missed dynamics.
- **Fixed-step → Fixed-step size (fundamental sample time)** (`auto`): the constant step. `auto` = **GCD of periodic discrete sample times**, else the `/50` rule, else 0.2 s; with Sine/Signal Gen blocks also `min(.../50, ⅓·1/Freq_max)`. **Manual rule:** step must be **≤ smallest discrete sample time** and **all discrete sample times must be evenly divisible by it**; capture the **fastest** dynamics (≤ ⅓ of the shortest period).

---
Related: [[Custom-Tooling-Backlog]] · [[design-philosophy]] · [[Agent-Skills-for-Marine-Robotics]]

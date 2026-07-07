---
name: development-method
description: How to develop engineering/modeling work reliably — the build loop (understand → consult docs → simplest-equivalent-with-foresight → build incrementally → verify against spec → keep clean), plus debugging discipline (verify don't assume, read the real checker early, verify connections, revert debug artifacts, beware stateful environments) and learning-as-you-go. Use when building/editing/modeling anything, debugging a failure, or before claiming work is correct or complete.
---

# Development Method — the way of working

Distilled from MIT/Triton course work (Simulink, but tool-agnostic). **v0.1 — grows.** Source: vault `Concepts/design-philosophy.md` + session post-mortems.

## The build loop (every task)
1. **Understand first** — read the current state (model/code/data, names, connections) before changing anything.
2. **Consult the docs** — check the actual options/parameters to pick the *most appropriate* primitive, not the first idea.
3. **Simplest equivalent — *with foresight*.** Prefer the one-block / built-in solution over a hand-assembled combo — *unless a known upcoming requirement argues otherwise.* Signal-vs-parameter rule: if a value will **change at runtime**, model it as a **switchable signal**, not a baked-in parameter. Foresight beats local minimalism.
4. **Build incrementally** — do exactly the task at hand; don't run ahead of the spec.
5. **Verify against the spec** — see Discipline below.
6. **Keep it clean** — remove dangling stubs/clutter, tidy layout, label signals, color by role; then move on (don't over-polish).

## Debugging & verification discipline
- **"It ran" ≠ "it's correct."** Always compare output to the spec / analytic expectation / reference signal. Confirm ≈0 error (or within tolerance) before claiming success. *This is the single highest-value habit* — it catches the bugs that compile cleanly.
- **Read the real feedback EARLY; don't over-theorize.** When a grader/test/reference fails, inspect the *actual* checker (its reference data, bounds, the failing plot) before hypothesizing. Escalating to ground truth early beats hours of plausible-but-wrong theories.
- **Verify connections/params after building**, not just that blocks exist — wiring silently crosses (e.g. two ports fed by the same source). Read back what's actually connected.
- **Revert debugging artifacts** before submitting — temporary `StopTime`/solver/logging/flags changed while diagnosing will fail a grader even when the logic is perfect. Leave the artifact in a clean, submittable state.
- **The environment is stateful — beware side effects.** Tools may run in a shared/global scope (e.g. MATLAB MCP `evaluate` runs in the *base* workspace) → never name a script local after a live model constant; don't clobber shared state.
- **Bisect / change one thing at a time.** Characterize a system by sweeping one parameter and reading the effect, not guessing.

## Learning-as-you-go
- Explain the *why*, not just the *how* — understanding compounds; cargo-culting doesn't.
- Capture atomic concepts as you hit them (one idea per note), link them, and re-distill collections into skills periodically.
- Treat current understanding as **provisional**; correct the record as you learn.

Related habits live in the `simulink-modeling-best-practices` and `simulink-programmatic-editing` skills.

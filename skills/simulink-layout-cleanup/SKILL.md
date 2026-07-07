---
name: simulink-layout-cleanup
description: Use when a Simulink model has grown cluttered or into "spaghetti" — blocks scattered outside their stage/area boxes, long backward or crossing wires, a wide signal fan-out, inconsistent block colors, or a placeholder/PII header — and you need a layout/cleanup/readability pass ("is this friendly to the human eye?", "tidy this model", "declutter the canvas"). For programmatic (MATLAB-MCP) refactoring of a model that already compiles.
---

# Simulink layout cleanup — the readability pass

Make a working-but-messy model **read as its architecture**: the top level should scan left→right as the pipeline (e.g. **SENSE → THINK → ACT**), ideally one block per stage. **v0.1 — grows.**

**Core principle — layout is behavior-neutral.** Grouping, moving, coloring, and line↔tag swaps must NOT change results. So the proof you "didn't break it" is **Update Diagram stays green at every step + a `print`→`Read` screenshot that is actually friendlier** — NOT a simulation. Never `sim()` to "check" a layout edit (it's the wrong tool, and many projects forbid sims).

**REQUIRED SUB-SKILL:** wiring / screenshot / `arrangeSystem` primitives live in `simulink-programmatic-editing`. Role palette in `simulink-color-coding`. Working loop (understand→incremental→verify) in `development-method`.

## The pass (every step ends green)
1. **Back up + baseline.** `copyfile` the `.slx` to a dated backup; confirm `set_param(mdl,'SimulationCommand','update')` is clean BEFORE editing (so any later red is provably *yours*).
2. **Understand.** `model_read` root depth 0 + an inventory of block / position / area-annotation / connections. Mark which blocks are clutter and exactly what will cross each future subsystem boundary.
3. **Encapsulate the clutter** into one subsystem per stage (COMPLEX→SIMPLE; see snippet), then auto-arrange its internals.
4. **Decide lines vs tags** for each boundary-crossing signal (rule below) and apply.
5. **Place blocks into their stage/area boxes**, resize the area annotations to wrap them, **recolor by role**, **fix the header** (scrub PII).
6. **Screenshot → Read.** Judge it the way the user will; nudge stragglers with a targeted `set_param(...,'Position',...)`.

## Lines vs Goto/From — the key judgment
The forward pipeline IS the story. Don't hide it behind tags (the boxes then look disconnected), and don't draw backward wires across the whole sheet (that is the spaghetti).

| Make it a **LINE** | Make it a **Goto/From tag** |
|---|---|
| Forward, adjacent-stage signals (SENSE→THINK→ACT) | Global / cross-cutting safety (E-Stop) fanning to every stage |
| The **primary** feedback (plant pose → controller) | **Peripheral taps**: to displays / scopes / loggers |
| Anything that stays inside one box | **Wide fan-out** where extra lines would run backward |

**Mixed is correct:** draw the primary line into the controller AND tag the secondary fan-out of the *same* signal. (Learned the hard way: the user *wants* visible lines between the top-level boxes — over-tagging everything makes the model read as three disconnected islands.)

## Encapsulate (the headline move)
```matlab
% Address by SID — display names may be misspelled. sids = the clutter blocks.
H = arrayfun(@(s) Simulink.ID.getHandle(sprintf('%s:%d',mdl,s)), sids);
Simulink.BlockDiagram.createSubsystem(H);   % ⚠ returns NOTHING: never `ss = ...`
                                            %   -> "Too many output arguments", AND the call then doesn't run
ss = get_param(H(1),'Parent');              % locate the new subsystem via a child's Parent
set_param(ss,'Name','Mission Controller');
Simulink.BlockDiagram.arrangeSystem(ss);    % tidy internals
set_param(mdl,'SimulationCommand','update');% must stay green
```
Boundary goal: **few, well-named ports.** `createSubsystem` names new ports from existing signal names — so name the crossing signals first (`set_param(line,'Name',...)`).

## Sweep dangling lines after any block delete
Deleting a Goto/From/block leaves a **dangling line** on the freed port (often a long full-width red line; the model still compiles green) → the **next `add_line` fails `"destination port already has a line"`**. Order matters: `delete_line` FIRST, then `delete_block`, then sweep:
```matlab
for L = find_system(mdl,'FindAll','on','Type','line')'
   if get_param(L,'SrcPortHandle')==-1 && all(get_param(L,'DstPortHandle')==-1) && get_param(L,'LineParent')==-1
      delete_line(L);   % carries no signal -> safe
   end
end
```
(Diagnose branched/floating lines via `SrcPortHandle`/`DstPortHandle`/`Points` — `find_system`'s `SrcBlockHandle`/`DstBlockHandle` return -1 for them.)

## Common mistakes
| Mistake | Fix |
|---|---|
| Tagging the whole pipeline → the three boxes look disconnected | Keep forward inter-box + primary feedback as **lines**; tag only global + peripheral |
| `ss = createSubsystem(H)` → "Too many output arguments" | Call it **bare**; find the result via a child's `Parent` |
| `add_line` → "destination port already has a line" | A deleted block left a dangling line; `delete_line` first, then sweep `SrcPortHandle==-1` |
| Running `sim()` to verify a layout change | Layout is behavior-neutral → verify by compile-green + screenshot; honor any no-sims rule |
| Personal email / name written into the header | **Scrub PII** — the model may be pushed publicly; use a project/team header |
| Editing by display name | Address by **SID** (`Simulink.ID.getHandle`); `find_system` skips commented blocks unless `'IncludeCommented','on'` |
| Can't define a helper `function` inside `evaluate_matlab_code` | Inline the loop, or `Write` a `.m` helper onto the path (`evaluate` is base-workspace, not a script) |

Pairs with `simulink-modeling-best-practices` (what to build). From MIT/Triton capstone layout work.

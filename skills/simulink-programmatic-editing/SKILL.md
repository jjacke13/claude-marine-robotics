---
name: simulink-programmatic-editing
description: Concrete patterns and gotchas for building, editing, and verifying Simulink models programmatically through the MATLAB MCP (evaluate_matlab_code / model_read / model_edit) — adding blocks, wiring with port handles, branches and stubs, signal names, orientation/mirror, role colors, Scope/legend config, auto-layout, screenshots, and reading Onramp graders. Use when constructing or modifying a Simulink model via MATLAB code rather than the GUI.
---

# Simulink — programmatic editing via the MATLAB MCP

Distilled from MIT/Triton Onramp work. **v0.1 — grows.** Pairs with `simulink-modeling-best-practices` (what to build) and `development-method` (how to work).

## Workflow
- **`model_read` first** (scope `root`, depth `0`) to get block IDs, connections, and `derived_info` expressions. `u2=?` / `y1=?` means a port is **unconnected**.
- Prefer `model_edit` (add_block/connect/configure) for structural changes with auto-layout; drop to `evaluate_matlab_code` when you need precise positions, orientation, stubs, or verification.

## Building & wiring (MATLAB API)
- **Add a block:** `add_block('simulink/<Lib>/<Block>', '<model>/<Name>', 'Position',[l t r b])`. Libraries: `Sources/Constant`, `Math Operations/{Gain,Product,Sum,Subtract,Math Function}`, `Continuous/Integrator`, `Discrete/Unit Delay`, `Signal Routing/Switch`, `Sinks/Scope`.
- **Ports:** `ph=get_param(blk,'PortHandles')` → `ph.Inport(k)`, `ph.Outport(k)`.
- **Wire:** `add_line(mdl, srcPort, dstPort, 'autorouting','on')` or string form `add_line(mdl,'Blk/1','Blk2/2','autorouting','on')`.
- **Branch:** add another `add_line` from an already-connected outport — it forks the signal.
- **Stub (dangling, labeled):** `L=add_line(mdl,[x1 y1; x2 y2])` where one end coincides with a port; then `set_param(L,'Name','sig')`. To later connect it, delete the stub (`delete_line(get_param(port,'Line'))`) and add the real line.
- **Name a signal:** `set_param(lineHandle,'Name','v')` (drives Scope legends, graders).
- **Replace a connection:** a destination port holds one line — delete it first (`delete_line`) or `connect` replaces it.

## Appearance
- **Mirror / rotate** (Ctrl+I / Ctrl+R equivalent): `set_param(blk,'Orientation','left')` (mirror, output faces left) / `'right'|'up'|'down'`.
- **Role color:** `set_param(blk,'BackgroundColor','green')` — sources=green, processing=lightBlue, logic/decision=orange, sinks=gray (see `simulink-color-coding`).
- **Auto-layout:** `Simulink.BlockDiagram.arrangeSystem(mdl)` — the built-in "Arrange" (states in a row, terms below, flips feedback blocks).
- **Scope:** `set_param(scope,'NumInputPorts','2')`; legend on via `cfg=get_param(scope,'ScopeConfiguration'); cfg.ShowLegend=true;` (**`true`, not `'on'`**).

## Verify & inspect
- **Compile/update:** `set_param(mdl,'SimulationCommand','update')`; read resolved rates with `get_param(blk,'CompiledSampleTime')` (≠ the dialog value).
- **Simulate & log:** enable per-port `set_param(port,'DataLogging','on','DataLoggingNameMode','Custom','DataLoggingName','x')`, `out=sim(mdl)`, `out.logsout.get('x').Values.Data`. **Turn logging back off** after (artifact hygiene).
- **Read an Onramp grader:** `get_param(saBlock,'DialogParameters')` (params like `t_ans`, `y_ans`, `range`); reference data lives in the **model workspace** (`get_param(mdl,'ModelWorkspace').getVariable('y_ans')`); deeper logic via the block's `maskInitFcn`. The check is often a **band** `[lower, upper]±range`, not an exact curve.
- **Screenshot:** `print(['-s' mdl],'-dpng',f)` (model) or full screen via `java.awt.Robot` → read the PNG (the only way to see the task panel / Assessment-pane plot).

## Gotchas
- **`evaluate_matlab_code` runs in the BASE workspace** → never use a script local named after a model constant (`g=...` clobbered gravity). Use safe names (`mdl`, `pX`, `bh`).
- **`find_system(mdl,'FindAll','on',...)` returns a numeric handle array** — index with `()` not `{}`; `get_param(line,'Name')` may return a cell for branched lines.
- A block's `BlockType` ≠ its library name (Math Function → `Math`; Subtract → `Sum`); match by `Name` when types collide.
- Removing a dangling stub: a line with `SrcPortHandle==-1` or `DstPortHandle==-1` carries no signal — safe to `delete_line`.

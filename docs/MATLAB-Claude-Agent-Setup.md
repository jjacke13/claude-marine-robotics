# MATLAB + Claude Code (Agentic) — Reproducible Setup

Connect an AI coding agent (Claude Code) to a **live MATLAB/Simulink session**, with
Simulink-specific tools, agent skills, visual model viewing, and auto-reconnect on every launch.

> **Verified:** Windows 11 · MATLAB R2026a · Claude Code 2.1.158 · Simulink Agentic Toolkit `SATK-v2026.05.21` · _2026-05-30_
>
> Paths use `%USERPROFILE%` (= `C:\Users\<you>`). On macOS/Linux use `~`, `getenv('HOME')`, and the matching binary name (see Step 1).

---

## ⚡ One-shot checklist (run top-to-bottom)

> The fast path — no explanation. See the full guide below if anything is unclear.

- [ ] **Prereqs:** `matlab` on PATH (R2023a+ with Simulink) · `claude --version` · `git --version`
- [ ] Download core-server binary (Step 1) → run `"…\matlab-mcp-core-server-win64.exe" --setup-matlab`
- [ ] `claude plugin marketplace add "https://github.com/matlab/matlab-agentic-toolkit"`
- [ ] `claude plugin install matlab-core@matlab-agentic-toolkit`
- [ ] Download `agenticToolkitInstaller.mltbx` (Step 3)
- [ ] In MATLAB: `matlab.addons.toolbox.installToolbox("…\agenticToolkitInstaller.mltbx")`
- [ ] In MATLAB: `setupAgenticToolkit("install")` → choose **Simulink / Claude Code / global / confirm**
- [ ] In MATLAB: `addpath(fullfile(getenv('USERPROFILE'),'.matlab','agentic-toolkits','simulink'))` then `satk_initialize`
- [ ] Create `%USERPROFILE%\Documents\MATLAB\startup.m` (content in Step 4)
- [ ] Keep MATLAB **open** → restart Claude Code (`/exit`, `claude`) → `/mcp` shows `matlab` ✓ connected
- [ ] Smoke test: ask the agent _“List installed toolboxes”_

---

## What you get

- The agent connects to your **running** MATLAB session (existing-mode MCP).
- **6 Simulink tools:** `model_overview`, `model_read`, `model_edit`, `model_query_params`, `model_resolve_params`, `model_test` — plus base tools (evaluate code, run `.m` file, run test, static code check, detect toolboxes).
- **Skills:** MATLAB Core + Model-Based-Design (building / simulating / testing models, requirements, bug reports).
- **Visual model viewing** (agent prints the model to PNG, then reads the image).
- **Auto-reconnect:** every MATLAB launch shares the session via `startup.m`.

## Prerequisites

- **MATLAB R2023a+** with **Simulink**, and `matlab` on the system **PATH**.
  _(Simulink toolkit: R2023a+ · MATLAB toolkit: R2020b+ · core server: R2021a+.)_
- **Claude Code** CLI — verify `claude --version`
- **Git** — verify `git --version`

> Other MCP-capable agents (Copilot, Codex, Gemini CLI) are supported by the MathWorks toolkits — see the repo READMEs in [Sources](#sources).

---

## Step 1 — MATLAB MCP Core Server companion toolbox

Installs the MATLAB-side helper `shareMATLABSession` (used to share your live session). Once per machine.

**1a.** Download the binary from the [latest release](https://github.com/matlab/matlab-mcp-core-server/releases/latest):

| Platform | Asset |
|---|---|
| Windows | `matlab-mcp-core-server-win64.exe` |
| Linux | `matlab-mcp-core-server-glnxa64` |
| macOS | `matlab-mcp-core-server-maca64` (Apple) / `-maci64` (Intel) |

**1b.** Run its one-time MATLAB setup from a terminal:

```bash
"C:\path\to\matlab-mcp-core-server-win64.exe" --setup-matlab
# Expect: "Successfully setup MATLAB."
```

> You do **not** need to register this binary as an MCP server yourself — Step 3 registers its own server named `matlab`. After 1b you can delete this downloaded binary.

## Step 2 — MATLAB Agentic Toolkit (agent **skills**)

Skills only — does **not** modify your MCP config.

```bash
claude plugin marketplace add "https://github.com/matlab/matlab-agentic-toolkit"
claude plugin install matlab-core@matlab-agentic-toolkit
```

## Step 3 — Simulink Agentic Toolkit (6 Simulink tools + skills)

**3a.** Download `agenticToolkitInstaller.mltbx` from the [latest release](https://github.com/matlab/simulink-agentic-toolkit/releases/latest) _(verified: `SATK-v2026.05.21`)._

**3b.** In the **MATLAB Command Window** — setup is **interactive**, answer the prompts:

```matlab
matlab.addons.toolbox.installToolbox("C:\path\to\agenticToolkitInstaller.mltbx")
setupAgenticToolkit("install")
%   When prompted:  Toolkit = Simulink | Agent = Claude Code | Scope = global | confirm
addpath(fullfile(getenv('USERPROFILE'),'.matlab','agentic-toolkits','simulink'))
satk_initialize
```

This registers a Claude Code MCP server (user scope) named **`matlab`**:

```
%USERPROFILE%\.matlab\agentic-toolkits\bin\matlab-mcp-core-server.exe
  --matlab-session-mode=existing
  --extension-file=%USERPROFILE%\.matlab\agentic-toolkits\simulink\tools\tools.json
```

**Verify:**

```bash
claude mcp list      # expect:  matlab ...  ✓ Connected
```

## Step 4 — Auto-share on every MATLAB launch (`startup.m`)

Create `%USERPROFILE%\Documents\MATLAB\startup.m`:

```matlab
try
    satkDir = fullfile(getenv('USERPROFILE'), '.matlab', 'agentic-toolkits', 'simulink');
    if isfolder(satkDir); addpath(satkDir); end
    if exist('satk_initialize','file')
        satk_initialize;   % adds toolkit paths, shares this session, validates
        disp('[startup] Agentic Toolkit ready -- MATLAB session shared for the agent.');
    else
        warning('[startup] satk_initialize not found under %s', satkDir);
    end
catch ME
    warning('[startup] Agentic Toolkit auto-init failed: %s', ME.message);
end
```

> macOS/Linux: file lives at `~/Documents/MATLAB/startup.m`; use `getenv('HOME')` instead of `getenv('USERPROFILE')`.

## Step 5 — Activate

1. Keep MATLAB **open** (existing-mode needs a live, shared session).
2. Restart Claude Code: `/exit` then `claude`.
3. In Claude Code: `/mcp` → confirm `matlab` is connected.
4. Smoke test — ask the agent: _“List installed toolboxes”_ or _“Describe the open model.”_

---

## Daily use (steady state)

```
launch MATLAB  →  startup.m auto-shares session  →  open Claude Code  →  connected
```

Close MATLAB? Just reopen it — `startup.m` re-shares automatically.

## Tips / gotchas

- **existing-mode requires MATLAB open + shared.** If `matlab` won't connect: ensure MATLAB is running, run `satk_initialize` (or `shareMATLABSession`) in it, then re-check `claude mcp list`.
- **Visual model view (no extra tool):** have the agent run, in MATLAB:
  ```matlab
  print('-s<ModelName>','-dpng','-r150', fullfile(tempdir,'view.png'))
  ```
  then read/open that PNG. _(MCP tools return data, not images.)_
- Multiple MATLAB instances are fine — the server connects to the **most recently shared** one.
- Remove the server: `claude mcp remove matlab -s user`

## Key files / locations

| What | Where |
|---|---|
| MCP server config | `%USERPROFILE%\.claude.json` (server: `matlab`) |
| Toolkit binary | `%USERPROFILE%\.matlab\agentic-toolkits\bin\matlab-mcp-core-server.exe` |
| Simulink tools def | `%USERPROFILE%\.matlab\agentic-toolkits\simulink\tools\tools.json` |
| Startup script | `%USERPROFILE%\Documents\MATLAB\startup.m` |

## Sources

- MATLAB MCP Core Server — <https://github.com/matlab/matlab-mcp-core-server>
- MATLAB Agentic Toolkit — <https://github.com/matlab/matlab-agentic-toolkit>
- Simulink Agentic Toolkit — <https://github.com/matlab/simulink-agentic-toolkit>

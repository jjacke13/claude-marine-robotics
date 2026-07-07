# claude-marine-robotics

**Custom [Claude Code](https://code.claude.com) skills and subagents for marine-robotics and Simulink model-based design** — grown while building an autonomous surface vessel (USV) during MIT 2.017J, [Triton Labs](https://tritonlabs.org).

On the final field day the boat these tools helped build — a converted Pro Boat Horizon Harbor 30" tug on a Raspberry Pi 4B — autonomously ran a dock-to-dock mission, circled a buoy, drove a figure-eight, and steered around buoys that had drifted off-station on the current (GPS planned the route; lidar handled reality; a behavior arbiter mediated). These are the reusable tools from that work.

## What's here

### `skills/` — agent skills
Each skill was written *after* solving a real problem, in the pattern **procedure + worked example + a "gotchas" table of the exact failures hit**. That pattern is the transferable idea; the marine/Simulink content is the proving ground.

**Simulink / model-based design**
- `simulink-programmatic-editing` — building & editing models through the MATLAB MCP (port handles, SIDs, dangling-line sweeps, screenshots)
- `simulink-modeling-best-practices` — modeling dynamic systems from equations; discrete controllers; sample-time/solver pitfalls
- `simulink-behavior-arbitration-autonomy` — the THINK stack: Pure Pursuit + VFH + arbiter, incl. the `==NaN`-is-always-false trap
- `simulink-layout-cleanup` · `simulink-color-coding` — readability passes on working models
- `simulink-cv-template-matching` — colored-object detection pipelines
- `simulink-rc-servo-esc-actuation` — the ACT stage on Arduino (pin-PWM) and Raspberry Pi (PCA9685 pHAT over I²C)

**Marine sensing & autonomy**
- `marine-sensor-modeling` — forward (non-ideal) sensor models: range, resolution, noise, bias/drift, lag
- `sensor-processing-and-fusion` — the inverse: cleaning & fusing real sensor data into a trustworthy state estimate
- `real-image-to-occupancy-world` — turn a satellite/map image into a navigable `occupancyMap` (water=free/land=occupied)

**Method**
- `development-method` — the build loop + debugging discipline that found every root cause (verify don't assume; read the real checker; one change per deploy)

**General-purpose (not marine-specific, included for completeness)**
- `defuddle` (clean web extraction) · `json-canvas` · `obsidian-markdown` · `obsidian-bases` · `obsidian-cli`

### `agents/` — subagents
A design team mirroring the Sense-Think-Act architecture:
- `marine-robotics-professor` — systems-integration LEAD (framing, architecture, delegation)
- `perception-sensors-engineer` — SENSE
- `autonomy-software-engineer` — THINK
- `controls-engineer` — ACT

### `docs/` — how to run the tools, and where they're going
- **`MATLAB-Claude-Agent-Setup.md`** — reproducible guide to connect Claude Code to a **live MATLAB/Simulink session** over MCP (the bridge that makes the Simulink skills usable). One-shot checklist, verified versions, Windows/macOS/Linux.
- **`Custom-Tooling-Backlog.md`** — the roadmap: the ranked marine-autonomy tools still worth building (MOOS-IvP, COLREGs, NMEA, ASV guidance, …) — the ecosystem gaps this project set out to fill.
- **`Agent-Skills-for-Marine-Robotics.md`** — a researched catalog of existing Claude skills / MCP servers for an ASV build, and where the gaps are.
- **`Modeling-Best-Practices.md`** — the source heuristics that were distilled into `simulink-modeling-best-practices`.
- **`Hardware.md`** — the boat (converted Pro Boat Horizon Harbor 30" tug) + conversion BOM + the hardware-specific integration lessons.

## Install

Drop into your Claude Code config:
```bash
cp -r skills/*   ~/.claude/skills/
cp    agents/*.md ~/.claude/agents/
```
Skills load on demand by their `description`; agents appear via `/agents` and the `Agent` tool. Nothing here is machine-specific.

## Related
The full story — the field debugging, the six lessons on building agent toolchains, the MATLAB+Claude MCP setup guide, and the hardware BOM — lives in the case-study writeup (Triton Labs vault). These skills are the distilled, reusable core.

---
*MIT 2.017J - MIT Triton Summer school · June 2026 · built with Claude Code + a live MATLAB/Simulink session over MCP.*

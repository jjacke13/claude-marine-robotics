---
type: resource
tags:
  - resource
  - robotics
  - skills
  - asv
created: 2026-05-30
---

# 🤖 Agent Skills & MCP Servers for the ASV

> [!info] What this is
> Repo-verified catalog of Claude **Skills** and **MCP servers** useful for the Triton autonomous-vessel build. **Capture now, install per phase** (each needs a toolchain we don't have yet). Researched 2026-05-30.
> **Skill** = a `SKILL.md` folder (instructions the model reads). **MCP server** = a running process exposing live tools.

> [!warning] The marine-autonomy gap
> No skill/MCP exists for **MOOS-IvP, COLREGs, NMEA, AIS, or ASV/USV guidance**. That's our build target → [[Custom-Tooling-Backlog]].

## Install per phase

### Controls — relevant now (pairs with Simulink)
- **control-skills** + `ctrlsys` — PID/LQR tuning, Kalman/EKF. *Community, license unstated — vet first.*
  `claude plugin marketplace add https://github.com/jamestjsp/control-skills`

### Embedded / firmware — build phase
- **arduino-cli plugin** — build/flash Arduino (ESP32/RP2040/STM32). `claude --plugin-dir <repo>` (needs `arduino-cli`)
- **platformio-mcp** *(MCP)* — build/flash/**serial-monitor** + diagnostics. `npx platformio-mcp install --claude`

### Robotics / ROS — if the RPi runs ROS 2
- **ros-mcp-server** *(MCP, Apache-2.0)* — live ROS 1/2 control (topics/services/actions/sensors). `claude mcp add ros-mcp -- uvx ros-mcp --transport=stdio` (needs `uv` + rosbridge)
- **ros2-engineering-skills** *(Skill)* — ROS 2 patterns (Nav2, ros2_control, real-time). `claude plugin marketplace add dbwls99706/ros2-engineering-skills`
- **robotics-agent-skills** *(Skill bundle)* — ros1/ros2, bring-up (systemd/udev/watchdog), web-telemetry. copy into `.claude/skills/`
- **gazebo-mcp** *(MCP)* — drive a Gazebo sim before sea trials. clone + run

### Hardware design — CAD / PCB
- ⭐ **text-to-cad / CAD Skills** *(Skill, MIT)* — CAD→STEP/STL + **URDF/SDF** + 3D-print slicing. `claude plugin marketplace add earthtojake/text-to-cad`
- **KiCAD-MCP-Server** *(MCP, MIT)* — schematic/route/DRC, JLCPCB export
- **tscircuit/skill** *(Skill, MIT)* — PCB-as-code (TSX) · **FreeCAD MCPs** — `neka-nat/freecad-mcp` et al.

## Catalogs to browse
- [cadskills.xyz](https://www.cadskills.xyz/) — most on-topic (CAD/robotics/hardware)
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) · [claudeskills.info](https://claudeskills.info)
- [anthropics/skills](https://github.com/anthropics/skills) — official, but **no robotics** (format reference only)

## How to install a `SKILL.md` (user scope)
Drop the skill folder at `~/.claude/skills/<name>/SKILL.md` → auto-discovered after a Claude Code restart. Or `claude plugin marketplace add <owner/repo>` then `claude plugin install <plugin>@<marketplace>`.

## Rescan 2026-06-02 — new & confirmed (2 parallel research agents)
**The 2026-05-30 catalog still holds; the marine-autonomy gap is re-confirmed** (no MCP/skill for MOOS-IvP / COLREGs / NMEA / ASV-guidance). New concrete items:

**Marine domain frameworks (adopt/learn — not Claude tools, but the canon):**
- ⭐ **MOOS-IvP** — MIT-native, *active* (DAWG'26); IvP-Helm decision layer + built-in **`BHV_AvdColregs`** COLREGs behavior. https://github.com/moos-ivp/moos-ivp
- **Fossen MSS** (MATLAB/Simulink GNC + LOS guidance) https://github.com/cybergalactic/MSS · **PythonVehicleSimulator** https://github.com/cybergalactic/PythonVehicleSimulator — *Simulink-native, fills ASV-guidance.*
- **VRX 3.0** (Gazebo Harmonic + ROS2 Jazzy, WAM-V, MATLAB bridge) https://github.com/osrf/vrx — free USV digital twin. Also **HoloOcean**, **Stonefish** (perception/underwater lean).
- **pynmea2** (NMEA-0183, mature) https://github.com/Knio/pynmea2 · **canboat** (NMEA-2000). **ArduPilot Rover/ArduBoat** (`FRAME_CLASS=2`) https://ardupilot.org/rover/docs/boat-configuration.html — low-level act-tier autopilot.

**New MCP edges (beyond the 05-30 list):**
- **arduino-mcp-server** (arduino-cli wrapper) https://github.com/hardware-mcp/arduino-mcp-server — alt to the arduino-cli plugin; Teensy via PJRC package.
- **mcp-remote-access** (SSH + UART → RPi) https://playbooks.com/mcp/rfingadam/mcp-remote-access · **jetsonMCP** (Jetson sysadmin) https://github.com/ajeetraina/jetsonMCP.

**LLM-in-marine references (design inspiration, all research prototypes — no MCP/Claude integration):**
- ⭐ **AI Captain** (Ocean Eng. 2025) — LLM mission planning + replanning over deterministic GNC, human-approved. The architecture to copy.
- **CORALL** — COLREGs-guided risk-aware LLM for MASS. · **llm-guided-mission-planning** (open code) https://github.com/Muhayyuddin/llm-guided-mission-planning — GPT-4 NL→symbolic plans (no COLREGs). · **MARTIAN**, **VTS-LLM** (traffic-service LLM).

**Verdict:** adopt at the *edges* (firmware/CAD/remote — see [[Custom-Tooling-Backlog]]); the MATLAB/Simulink core stays best-in-class; build our own for the 4 gaps. Full agent reports archived in chat 2026-06-02.

## Sources
- ros-mcp-server — https://github.com/robotmcp/ros-mcp-server
- ros2-engineering-skills — https://github.com/dbwls99706/ros2-engineering-skills
- robotics-agent-skills — https://github.com/arpitg1304/robotics-agent-skills
- text-to-cad — https://github.com/earthtojake/text-to-cad
- control-skills — https://github.com/jamestjsp/control-skills · ctrlsys — https://github.com/jamestjsp/ctrlsys
- arduino-cli plugin — https://github.com/lookfwd/arduino-cli-claude-plugin
- platformio-mcp — https://github.com/jl-codes/platformio-mcp
- gazebo-mcp — https://github.com/kvgork/gazebo-mcp
- KiCAD-MCP-Server — https://github.com/mixelpixx/KiCAD-MCP-Server

Related: [[Triton-Vessel]] · [[Custom-Tooling-Backlog]]

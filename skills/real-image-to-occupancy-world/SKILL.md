---
name: real-image-to-occupancy-world
description: Use when turning a real map or satellite image into a navigable Simulink/MATLAB simulation world for a mobile robot or USV — building an occupancyMap/binaryOccupancyMap from an image (water=free/land=occupied), placing mission waypoints and a home dock in world meters, and verifying a free-water start pose. Triggers — "make a sim world from a map image", "occupancy grid from satellite", "place waypoints in meters", "grid2world / world2grid", "robot start crashes lidar / Expected pose non-NaN". From MIT 2.017J Think Lab (Tutorial 4).
---

# Real Image → Occupancy World

**v0.1 — grows as we learn.** Turn a scaled map/satellite image into a navigable `occupancyMap` so a sim robot's lidar, VFH, and visualizer all share one world. **The world is a WORKSPACE OBJECT, not saved in the `.slx`** → ship a setup script that rebuilds it every session.

## Procedure
1. **Classify the image:** convert to a binary mask so **LAND = occupied (1), WATER/free = 0** (color threshold — e.g. satellite water is dark + blue: `(B−R>6)&(brightness<150)` — then `imfill` holes, `bwareaopen`, keep the largest water blob). Keep the original **color** image as a backdrop; draw the coastline with `visboundaries(water)` (sea↔land border) — don't recolor it.
2. **Build the map:** `map = occupancyMap(double(~water), resolution)` (occupied=1). World limits = `GridSize / resolution`. Confirm `map.XWorldLimits`, `map.YWorldLimits`. Pick `resolution` (cells/m) so cells are square (world size = image px / resolution).
3. **Waypoints + home** as N×2 `[x y]` arrays **in world meters** — pick pixels then `grid2world(map,[row col])`. If a single Stateflow output port selects mission-vs-home, keep both arrays the **same N×2**.
4. **Wire by NAME:** the Lidar/VFH/Visualizer blocks reference the map + `scanAngles` + sensor offset + maxRange by **workspace-variable name** (`mapName=map2`, `RobotRadius=L`, …) — keeps the model portable, but means those vars must exist in the base workspace at sim time.
5. **★ Free-water start check (critical):** `getOccupancy(map, start_xy) == 0` BEFORE simulating. Starting in an occupied cell crashes the lidar: *"Expected pose to be non-NaN."*
6. **Seed start near waypoint 1** — Pure Pursuit projects onto the nearest point of the waypoint polyline and will shortcut a far start.
7. **Persist:** save the workspace (`.mat` with the map + constants + waypoints + startPose) **and** a setup `.m`/`.mlx` that rebuilds them, **and** an annotated PNG of the world. **Re-run the setup script every MATLAB restart** (else a `BlkParamUndefined` cascade — the model can't store the map object).

## Pixel ↔ meter
`world = grid2world(map,[row col]);`  `grid = world2grid(map,[x y]);` — always state units. Resolution sets scale: `cells / resolution = meters`. occupancyMap row 1 = top = max-Y (Y is flipped vs image rows — `grid2world` handles it).

## ★ Worked example (verified harbor)
`occupancyMap`, `GridSize=[623 633]`, `resolution=5` cells/m → world **126.6 × 124.6 m**, from a Google-Maps satellite (`map2.png`, water=free/land=occupied). Mission `[44.7 85.5; 21.7 45.5; 67.9 45.5; 44.7 85.5]` (closed triangle, m); Home/Dock `[99.3 64.7]` (×4 to match the 4×2 mission). `scanAngles`=51 beams over ±π/2 (front 180° fan). Persisted as `HarborWorkspace.mat` + `HarborSetUp.m` + `HarborMap_annotated.png` (setup script locates the `.mat` beside itself via `mfilename` → folder-independent).

## Gotchas
- **Map not in the `.slx`** → setup script every restart.
- **Start must be free water**; seed near WP1.
- **MCP `evaluate` runs in the base workspace** — never name image locals after model constants (`R`/`L`/…) or you clobber them (see [[development-method]]).
- A live visualizer (`Visualizer2D`) shows the **B/W occupancy**, not the color image — render the color view separately (trajectory over the satellite).

Pairs with [[simulink-behavior-arbitration-autonomy]] (the THINK stack that navigates this world). Build via the MATLAB MCP per [[simulink-programmatic-editing]]. From MIT 2.017J Think Lab (Tutorial 4).

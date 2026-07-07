---
name: simulink-cv-template-matching
description: Use when detecting or locating a colored object in a camera feed in Simulink, building a computer-vision target-finder / buoy / marker tracker, wiring a Template Matching pipeline, doing color-channel segmentation with a Selector block, or configuring From Video Device for a vision algorithm. Symptoms it addresses — match errors on input type/dimension, a detector that works one second and fails the next (auto-exposure), template-larger-than-frame. From MIT 2.017J Sense Lab (Tutorial 2).
---

# Simulink CV Template Matching (Find-a-Colored-Target)

**v0.1 — grows as we learn.** The Computer Vision pipeline that turns a USB/RPi camera into a Perception sensor: search a live frame for a known template and return the target's (x,y). Maps onto Sense (acquire + reduce) → Think (match → location) → Act (mark/steer). A camera is a **Perception sensor, not a wire** — see `marine-sensor-modeling`.

> [!important] Two preconditions that silently break everything
> 1. **Kill the camera's auto-adaption FIRST.** In the camera's Edit Properties set **White Balance = Manual** and **Backlight Compensation = OFF**. Auto-exposure/WB changes pixel values frame-to-frame and will break any threshold/template tuned a moment earlier. This is sensor *calibration*, done outside Simulink, before any algorithm work.
> 2. **Template Matching needs single-precision float, on BOTH ports.** Convert the search image AND the template to `single`, and reduce BOTH to the same color channel — else you get dimension/type errors or a junk match.

## The pipeline (block chain + verified parameters)
A live RGB frame is m×n×3. Reduce to one channel (the target's dominant color), convert to float, match, mark.

| Stage | Block (toolbox) | Key parameters |
|---|---|---|
| Acquire | **From Video Device** (Image Acquisition) | VideoFormat = a format **your camera actually supports** (list via `imaqhwinfo`); pick a modest size + frame rate (lab ships 1024×576 @ 15 fps) to spare the CPU. Verify with **Preview**. |
| Color-space reduction | **Selector** (one per image stream) | **Number of input dimensions = 3; Index mode = One-based;** Dim1 = *Select all*, Dim2 = *Select all*, Dim3 = *Index vector (dialog)* = **1=R, 2=G, 3=B**. (Red buoy → 1.) Cuts data to ⅓ and simplifies the match. |
| Type conversion | **Image Data Type Conversion** (one per stream) | Output data type = **single**. Required by Template Matching. |
| Template source | **Image From File** | A **tight crop of the target** at roughly its on-camera size; **must be smaller than the search frame**. Shrink the file itself (`imresize`) rather than adding a Resize block. |
| Detect | **Template Matching** (Computer Vision) | **Match metric = Sum of absolute differences; Output = Best match location; Search method = Three-step** (fast, adaptive). Returns the (x,y) of the best match. |
| Output location | **Display** / signal to Think | The (x,y) is your Perception output — **bearing/centroid, NOT range**. |
| Mark / Act | **Draw Markers** (Computer Vision) | **Pts port = M-by-2 [x y]** (wire the match location here); Shape = Circle; Size e.g. 100 px; Color e.g. [255 200 200]; Draw in = Entire image. Overlay onto a To Video Display. |

*Minimum viable detector:* `From Video Device → Selector(channel) → Image Data Type Conversion(single) → Template Matching → Draw Markers → To Video Display`, with a matching Selector+conversion on the `Image From File` template branch.

## ★ Worked example — find a red buoy in a blue ocean
Goal: a webcam locates a printed red buoy and circles it.
1. **Camera config:** From Video Device dialog → Edit Properties → White Balance = Manual, Backlight Compensation = Off. Set VideoFormat to a supported MJPG size (e.g. `MJPG_1280x720` if 1024×576 is unsupported — check `imaqhwinfo('winvideo', id).SupportedFormats`). Preview to confirm a saturated, stable image.
2. **Make the template:** run once with a To Video Display, snip a tight crop of just the buoy, save `RedBuoyAtSeaTarget.jpg`. Ensure it is **smaller** than the frame (`imresize(img, 320/max(size(img,1),size(img,2)))`).
3. **Sense:** From Video Device → Selector (`[Select all, Select all, 1]`, NumDims 3, one-based) → Image Data Type Conversion (single). Identical Selector + conversion on the Image From File branch. (Red buoy → channel **1**.)
4. **Think:** both single-channel streams → Template Matching (SAD, Best match location, Three-step) → location feeds a Display and Draw Markers' Pts port.
5. **Act:** Draw Markers (Circle, size 100, [255 200 200], Entire image) on the raw image → To Video Display.
6. **Verify against reality, don't trust it:** run 30 s, pan the camera. Confirm the circle tracks the buoy. **Probe failure** (move fast, go off-edge, hand in frame, dim the lights) — CV is brittle to lighting/orientation/motion; note where it breaks. A single template match gives **location only, no range or robust ID** — hand that caveat to THINK.

## Common mistakes
- **Wrong Selector channel** — index 2/3 for a red target gives a near-blank channel and a silent match failure (not a crash). Red = 1, Green = 2, Blue = 3 (one-based); Dims 1&2 both "Select all".
- **Skipping the single-conversion on the template branch** — both ports must be `single` and same-channel; mismatch errors or junk-matches.
- **Template ≥ frame** — template must be strictly smaller (see [[imaq-from-video-device-gotchas]]).
- **Tuning the algorithm before fixing WB/exposure** — auto-adaption invalidates every tune.
- **Driving the camera/IMAQ adaptor rapidly over the MATLAB MCP** — it's fragile; configure params programmatically, then press Run in the UI ([[imaq-from-video-device-gotchas]]).

## Habits
- **A camera's "datasheet"** = resolution, frame rate, color space, and the lighting/exposure assumptions baked into the algorithm; budget those like any sensor's error → [[marine-sensor-modeling]].
- **Color-channel pick = cheapest segmentation** — match by dominant channel before reaching for full color segmentation/thresholding.
- **Document every signal line** (Raw Image, Red Only, Target Location…) and color-code the Sense/Think/Act regions ([[simulink-color-coding]]); place in the Sense block of the robot design pattern.
- Build it programmatically via the MATLAB MCP per [[simulink-programmatic-editing]]; verify per [[development-method]].
- **Next steps beyond rigid template matching:** color-based segmentation, and feature matching/tracking (robust to scale/rotation) for the RPi tugboat vision system.

Full background: vault `Lessons/Lab2 - Sense Lab.md`, `Lessons/L5 - Fundamentals of Marine Sensors.md`, `Concepts/imaq-from-video-device-gotchas.md`. From MIT 2.017J Sense Lab (Tutorial 2).

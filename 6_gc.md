# HobbyLaser — G-Code Generation & Streaming

## Overview
This document describes the full workflow implemented in the repository: **SVG / image → G-Code generation → settings window → 3 panes UI** (connection & GRBL settings, 3D view using three.js, status & timing). It covers generation, preview, streaming to a controller using the Chrome Web Serial API, and keyboard jogging.

---

## Table of Contents
1. Overview
2. Safety & Requirements
3. High-level user flow
4. G-Code generation details
   - SVG → vector (`svg2gc`)
   - Image → raster (`img2gc`)
   - Preamble / Postamble and metadata
5. Line formatting, numbering & checksum
6. 3D visualization (three.js)
7. Serial connection & streaming (Chrome WebSerial API)
   - Connect / disconnect
   - Serial reader & response parsing (`readSerialData`)
   - Send with retry & ACK (`sendWithRetry`)
   - Buffered streaming pipeline (`streamGCodeBuffered`)
   - Single-command overrides
8. Keyboard Jogging (with key-action table)
9. UI: state, progress and panels
10. Best practices & suggested improvements
11. Appendix: key code pointers

---

## Safety & Requirements
- Browser: Google Chrome / Chromium with Web Serial enabled.
- Controller: GRBL-compatible device or other firmware that accepts serial G-Code.
- **Laser safety**: never operate lasers without proper PPE, enclosures, and safety practices.

## High-level user flow
1. Load or draw an SVG or upload an image.
2. Open the "GCODE GENERATOR" settings, choose mode (`cutter`, `engrave`, or `image`), and set parameters.
3. Press `create` to generate G-Code (`obj2gc()` dispatches to `svg2gc()` or `img2gc()`).
4. Connect to the controller and stream the job.

## G-Code generation details
### SVG → vector (`svg2gc`)
Converts SVG paths to point arrays, builds contour/fill, outputs G0/G1/M3/M5 commands.

### Image → raster (`img2gc`)
Reads pixel data, maps brightness to laser power, and outputs scanline-based G-Code.

### Preamble / Postamble
Adds setup commands (`G21`, `G90`, optional `M8`) and a safe return (`M2`).

## Line formatting, numbering & checksum
Uses `formatGcodeLine()` and `checksum()` to prepend line numbers (`N`) and append checksum (`*`). Optional.

## 3D visualization (three.js)
Parses G-Code into 3D geometry (`LineSegments`) and colors by laser power. Supports live reconstruction during streaming.

## Serial connection & streaming (Chrome WebSerial API)
Manages connect/disconnect, reads serial data, parses `ok`/`error`/`alarm` messages, retries timed-out lines, and streams with a configurable buffer limit.

## Keyboard Jogging
````markdown
Supports both GRBL `$J=` real-time jog and fallback `G1` incremental moves.

| Key         | Axis / Action  | Step Size (default)  | Modifiers                                   |
|-------------|----------------|----------------------|---------------------------------------------|
| ArrowLeft   | X− (left)      | 1 mm                 | Shift = fast (10 mm), Alt = micro (0.1 mm)  |
| ArrowRight  | X+ (right)     | 1 mm                 | Shift = fast (10 mm), Alt = micro (0.1 mm)  |
| ArrowUp     | Y+ (forward)   | 1 mm                 | Shift = fast (10 mm), Alt = micro (0.1 mm)  |
| ArrowDown   | Y− (backward)  | 1 mm                 | Shift = fast (10 mm), Alt = micro (0.1 mm)  |
| PageUp      | Z+ (up)        | 1 mm                 | Shift = fast (10 mm), Alt = micro (0.1 mm)  |
| PageDown    | Z− (down)      | 1 mm                 | Shift = fast (10 mm), Alt = micro (0.1 mm)  |
| Space       | Stop motion    | —                    | —                                           |
````
---

## UI: state, progress and panels
Three panels: connection/GRBL controls, 3D view, and status/time display. Progress tracked via sent/total lines.

## Best practices & suggested improvements
- Modularize serial logic.
- Add firmware profiles.
- Offline simulation mode.
- Configurable line-number/checksum.
- Dynamic buffer size probing.

## Appendix: key code pointers
- `obj2gc()`, `svg2gc()`, `img2gc()`, `sendGCODE()`, `gcVIEW()`, `readSerialData()`, `sendWithRetry()`.

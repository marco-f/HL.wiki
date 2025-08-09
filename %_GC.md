# HobbyLaser — G-Code Generation & Streaming (English)

## Overview

This document describes the full workflow implemented in the repository: **SVG / image → G-Code generation → settings window → 3 panes UI** (connection & GRBL settings, 3D view using three.js, status & timing). It covers generation, preview, streaming to a controller using the Chrome Web Serial API, and keyboard jogging.

---

## Table of Contents

1. Overview
2. Safety & Requirements
3. High-level user flow
4. G-Code generation details

   * SVG → vector (`svg2gc`)
   * Image → raster (`img2gc`)
   * Preamble / Postamble and metadata
5. Line formatting, numbering & checksum
6. 3D visualization (three.js)
7. Serial connection & streaming (Chrome WebSerial API)

   * Connect / disconnect
   * Serial reader & response parsing (`readSerialData`)
   * Send with retry & ACK (`sendWithRetry`)
   * Buffered streaming pipeline (`streamGCodeBuffered`)
   * Single-command overrides
8. Keyboard Jogging (added)
9. UI: state, progress and panels
10. Best practices & suggested improvements
11. Appendix: key code pointers

---

> **Note**: this document is intended for the repository README and for contributors who want to understand or extend the generation and streaming logic.

## Safety & Requirements

* Browser: Google Chrome / Chromium with Web Serial enabled.
* Controller: GRBL-compatible device or other firmware that accepts serial G-Code.
* **Laser safety**: never operate lasers without proper PPE, enclosures, and safety practices. The project is provided **as-is** and the authors take no responsibility for unsafe use.

## High-level user flow

1. Load or draw an SVG or upload an image into the web UI.
2. Open the "GCODE GENERATOR" settings window and select a mode: `cutter`, `engrave`, or `image`. Configure parameters (min/max power, travel/engrave speeds, passes, rowsPerMM, Z height, air assist, filename).
3. Press `create` to generate G-Code. The orchestrator `obj2gc()` dispatches to `svg2gc()` or `img2gc()` depending on the mode. The result is passed to `sendGCODE()` which sets the preview and optionally auto-downloads the `.gcode` file.
4. Connect to the controller via the `connect` button and start streaming with `Send`. The streaming logic manages a software buffer, waits for `ok` acknowledgements, retries on timeout, and updates the 3D preview in real time.

## G-Code generation details

### SVG → vector (`svg2gc`)

* Converts SVG path(s) to arrays of points and builds contour and (if requested) fill/infill paths.
* Uses helper functions to convert `svgPath` to point lists and to Clipper-style paths for boolean operations.
* Output: sequences of `G0` moves (rapid travel), `M3`/`M5` for laser on/off, and `G1` for cutting/engraving segments.

### Image → raster (`img2gc`)

* Reads pixels from a canvas, maps pixel brightness to laser power (minPower → maxPower), and generates horizontal scan lines (or vertical depending on configuration).
* Supports multiple passes/layers and configurable resolution (rows per mm).

### Preamble / Postamble and metadata

* Generated G-Code includes a preamble with timestamp, units (`G21`), absolute coordinates (`G90`), and optional air assist commands (`M8`).
* Postamble returns the tool to safe position and may include `M2` or controller-specific termination.

## Line formatting, numbering & checksum

To improve reliability the tool can number lines and append a checksum using a simple XOR or byte-based checksum. The format used by the repo is typical of systems that expect `N<number> <command>*<checksum>` lines.

Helpers:

* `checksum(line)` — calculate XOR checksum of a string
* `formatGcodeLine(rawLine, n)` — prepend `N<n>` and append `*<checksum>`

> Note: not all firmwares require or accept line numbering + checksum. Make this behavior configurable.

## 3D visualization (three.js)

* Parser converts G-Code into geometric primitives (lines) and colors them according to laser power (S value) or modal state.
* `createObjFromGC(gcode)` creates a three.js `LineSegments` object representing the whole job.
* A streaming parser (`makeStreamParser(scene)`) allows incremental addition of segments while streaming to the controller, enabling a live reconstruction of the running job.

## Serial connection & streaming (Chrome WebSerial API)

Implementation uses the Web Serial Streams API (`port.readable`, `port.writable`) with `TextDecoderStream`/`TextEncoderStream` and async readers/writers.

### Connect / Disconnect

* `connectSerial()` prompts the user, opens the port with the selected baud rate, and sets up reader/writer handlers.
* `disconnectSerial()` gracefully cancels readers, closes the port, and clears state.

### Serial reader & response parsing (`readSerialData`)

* Continuously reads lines, normalizes them and dispatches events for:

  * `ok` acknowledgements
  * `error:` messages
  * `alarm:` states
  * `echo:` and `[` bracketed messages
* Ok responses are used to resolve promises waiting for ACK and to free buffer space for the sender.

### Send with retry & ACK (`sendWithRetry`)

* For each logical G-Code line the sender:

  1. numbers the line (optional),
  2. formats with checksum (optional),
  3. writes it to the serial writer,
  4. awaits an `ok` within `OK_TIMEOUT`, otherwise retries (with configurable retry limit).

This ensures each line is explicitly acknowledged by the firmware before being considered "sent".

### Buffered streaming pipeline (`streamGCodeBuffered`)

* Breaks the full G-Code into lines and streams them respecting a `BUFFER_LIMIT` to avoid overflowing the device input buffer.
* Tracks `pendingLines` and `pendingSizes` to know how much buffer is used; when `ok` arrives, the buffer is reduced and new lines are pumped.
* At the end the streamer can issue status queries (e.g. `?`) and finalize.

### Single-command overrides

* `sendToGRBL(command)` can send single commands like `$H`, `$X`, soft resets, or jogging commands.
* These use the same ACK-listener mechanism and are suitable for interactive controls.

## Keyboard Jogging (ADDED)

Two approaches are provided in the repo for keyboard jogging: **real-time jog using GRBL `$J=` command** (recommended if your firmware supports GRBL 1.1+), and **fallback incremental G1/G0 commands** for controllers that do not support `$J=`.

### Recommended: GRBL real-time `$J=` jogging

GRBL 1.1+ supports a real-time jogging mode via the `$J=` command which avoids queuing normal G-Code and is safer for interactive movement. Implementation notes:

* Check firmware version or allow user to enable `$J` mode in settings.
* Example JS pseudo-code to request a short incremental jog (relative mode):

```js
// Example: relative jog 1 mm on X at feed 200 mm/min using $J=
const jogCmd = "$J=G91 X1 F200" + "\n"; // no line-numbering or checksum for realtime $J
await writer.write(encoder.encode(jogCmd));
```

* Repeat keypresses, keydown/keyup handlers or `setInterval` while a key is held can produce continuous motion. Ensure to stop motion on keyup.
* Recommended key mapping:

  * ArrowLeft / ArrowRight → X axis jog
  * ArrowUp / ArrowDown → Y axis jog
  * `PageUp` / `PageDown` → Z axis jog
  * Modifiers: `Shift` for fast step, `Alt` for micro-step

### Fallback: incremental G0/G1 commands

If `$J=` is unavailable, send short `G91` relative moves and then `G90` back to absolute, or use single-line `G0`/`G1` commands with confirmation.

```js
async function sendJogRelative(dx, dy, dz, feed){
  // Build short relative move
  const lines = [
    "G91", // relative
    `G1 X${dx.toFixed(3)} Y${dy.toFixed(3)} Z${dz.toFixed(3)} F${feed}`,
    "G90"  // restore absolute
  ];
  for(const l of lines){
    await sendWithRetry(l);
  }
}
```

Notes:

* Use conservative step sizes for keyboard jog (e.g. 0.1mm for micro, 1mm for normal, 10mm for fast).
* Avoid very high feedrates when using fallback G1 mode.
* Add UI toggles to switch jog behavior between `$J` and `G1` modes.

## UI: state, progress and panels

* UI panels: left (connection, GRBL settings, quick commands), center (3D view with live reconstruction), right (status, elapsed/estimated times — under development).
* Progress bar updated from `sentLines / totalLines`, logs streamed to a console window and a limited circular buffer to avoid UI freeze.

## Best practices & suggested improvements

* Extract serial logic into a dedicated module for easier testing and reuse.
* Add firmware-compatibility profiles (GRBL v0.9 / v1.1 / Smoothieware / Marlin differences).
* Provide an offline simulation mode (dry-run) to animate the entire job without touching hardware.
* Make line-numbering and checksum optional; default to OFF unless explicitly enabled for compatibility.
* Allow dynamic `BUFFER_LIMIT` discovery by probing device behavior in a short startup routine.

## Appendix: key code pointers in the repo

* `obj2gc()` — orchestrator that calls `svg2gc()` and `img2gc()`.
* `svg2gc()` — SVG vectorization and G-Code generation.
* `img2gc()` — rasterization path generator.
* `sendGCODE(data)` — sets preview, optionally downloads file, and triggers `streamGCodeBuffered()`.
* `gcVIEW(gcode)` / `createObjFromGC(gcode)` — convert G-Code → three.js geometry.
* `readSerialData()` — serial read loop and dispatcher for `ok`, `error`, `alarm`.
* `formatGcodeLine()` / `checksum()` — helpers for line numbering and checksum.
* `sendWithRetry()` — reliable single-line sender with ACK waiting and retry.

---

If you want, I can also:

* produce a ready-to-paste `README.md` file (downloadable),
* extract selected code snippets from the repository and embed them into the markdown,
* create a translated Italian ↔ English toggle file.

Tell me which of these extra actions you want next.

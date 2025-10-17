# HobbyLaser – UI Overview

This page documents the functional areas of the **HobbyLaser** web app user interface (UI), providing a comprehensive overview of the available tools, their functions, and workspace organization.

## 1. Header Bar

- Fixed at the top.
- Height: **60px**.
- Elements:
  - Logo.
  - Buttons:
    - `Refresh`: reloads the page (`window.location.reload(true)`).
    - `UG`: opens this wiki
  - File input (hidden): `<input type="file">`.
  - Progress bar shown just below the bottom edge.

---

## 2. Main Drawing Area

- **Fullscreen canvas**, placed below the header.
- This is the main drawing surface for vectors, raster images, and toolpaths.

---

## 3. Rulers and Modular Grid

- **Rulers graduated in mm** along the top and left edges.
- **Modular grid** customizable in spacing and thickness.
- Supports **snap-to-grid** for precise object placement.

---

## 4. Dynamic Guides

- Adjustable guides created by clicking the intersection of rulers.
- Dynamically draggable from the shared origin.
- Useful for segmenting the workspace or aligning elements.

---

## 5. Configurable Work Area

- The workspace starts from coordinate **0/0**.
- Resizable by dragging the handle at the rulers' intersection.
- New dimensions are sent to the GRBL controller.

---

## 6. Raster Image Tools

- Direct import of **PNG/JPG** images onto the canvas.
- Available manipulations:
  - Resize, rotate, flip, gamma correction, move.
  - Script-based filters: dithering, halftone, crop.
- **Bitmap → vector** conversion via `potrace.js`.

---

## 7. Scripting Area (Editor Panel)

- Slide-out side panel (hidden by default).
- Uses **Ace Editor**.
- Features:
  - JavaScript syntax highlighting.
  - API to create shapes, transformations, boolean operations.
  - Shortcuts for drawing shapes (polyline, polygons, etc.).
  - Horizontally resizable.

---

## 8. Console Log Area

- Fixed panel at the bottom (**height: 80px**, resizable).
- Displays real-time messages:
  - Status, errors, confirmations.
  - Each line is **timestamped**.
- Max buffer: **200 lines**.

---

## 9. Console Bottom Bar

- Additional fixed bar **below the log panel**.
- Displays:
  - Mouse and cursor position.
  - Work area dimensions.
  - FPS counter.
- Buttons:
  - `Clear Log`: clears the output.
  - `OpenTA`: opens the editor.

---

## 10. GCode Generator Modal

- Modal window for G-code configuration.
- Modes:
  - **cutter**
  - **infill**
  - **image**
- Configurable parameters:
  - Power (min/max)
  - Travel/engraving speed
  - Number of passes
  - number of lines per mm
  - Z offset
  - air assist
  - jerk (acceleration)
- Buttons:
  - `Create`: generates G-code preview.

---

## 11. GCode Viewer & GRBL Controls

- Modal window for G-code visualization and machine control via GRBL.
- Interface divided into **three main panels**:

### 🔹 Left Panel – GRBL Control

- Dedicated to CNC/laser machine control.
- All buttons and shortcuts are initially disabled.
- On `connect`:
  - The browser requests access to the **serial port** (Web Serial API).
  - **User confirmation is required**.
  - Once connected, all motion controls become active.
- On `stop`:
 - Emergency stop
- On `stop`:
 - Emergency stop
- On `send ...`:
 - Sending gcode to the controller
- On `pause`:
 - Pauses the running job
- On `resume`:
 - Resume sending
- `Input area`:
 - Allows sending single commands to GRBL
- Displays real-time **status updates from the GRBL controller**:
  - States: `Idle`, `Run`, `Hold`, etc.
  - Executed commands.
  - **Estimated job duration**.
- The `GRBL Settings` button:
  - Opens a modal window with editable parameters (e.g. `$100`, `$110`, etc.).
  - On second click, the changes are sent to the controller.
  - The interface then returns to preview mode.
- Default baud rate: **115200**.
  - If GRBL changes this in the future, the PWA will automatically adapt.

### 🔹 Center Panel – 3D Viewer

- Interactive 3D visualization of the toolpath using **three.js**.
- When a job is generated:
  - A **static preview** of the full toolpath (from G-code) is displayed.
- During execution:
  - The static preview is **cleared**.
  - The path is **reconstructed dynamically**, segment by segment, in real time.
  - Allows following the actual execution visually on screen.

### 🔹 Right Panel – GRBL Status

- Displays:
  - HobbyLASER allows the generation of multiple gcode files, creates a list of entries (one for each element for which we have generated the gcode) with a name and three buttons 'preview', 'download', 'delete'.
  - **Estimated job duration**.
The buttons for print queues and the 'bounding-box' display are hidden by default (recommended use for PWA), to display them 'ctrl + X'
---

### Available Controls

- `connect`: opens the serial port and establishes connection.
- `send`: streams G-code with flow control.
- `pause / resume`: suspends or resumes execution.
- `stop`: immediately halts the job (emergency).
- `setGRBL`: toggles the GRBL settings panel.

---

````markdown

## 12. Jog Controls & Shortcuts

While connected to the GRBL board, you can move the machine manually using these keyboard shortcuts.  
Steps and feed rates can be customized dynamically:

| Shortcut                   | Action                                | Example                    |
|----------------------------|---------------------------------------|----------------------------|
| Ctrl + ↑ ↓ ← →             | Jog on X/Y axis (slow step)           | `Ctrl + ↑`                 |
| Ctrl + Shift + ↑ ↓ ← →     | Jog on X/Y axis (fast step)           | `Ctrl + Shift + →`         |
| Ctrl + Pag↑ / Pag↓         | Jog on Z axis (slow step)             | `Ctrl + Pag↓`              |
| Ctrl + Shift + Pag↑ / Pag↓ | Jog on Z axis (fast step)             | `Ctrl + Shift + Pag↑`      |
| Shift + F / G / R          | Feed override: + / - / reset          | `Shift + G`                |
| Shift + S / D / X          | Spindle override: + / - / reset       | `Shift + D`                |
| Shift + Z / A / Q          | Rapid override: + / - / reset         | `Shift + A`                |
| Ctrl + Alt + F + [0–9]     | Set fast step (1–9)                   | `Ctrl + Alt + F + 5`       |
| Ctrl + Alt + D + [0–9]     | Set default step (1–9)                | `Ctrl + Alt + D + 2`       |
| Ctrl + Alt + X + [0–9]     | Set XY feed rate (×100)               | `Ctrl + Alt + X + 8 → 800` |
| Ctrl + Alt + Z + [0–9]     | Set Z feed rate (×100)                | `Ctrl + Alt + Z + 4 → 400` |
| Ctrl + Esc                 | Emergency stop (soft reset)           | `Ctrl + Esc`               |

Each shortcut allows precise control over positioning and speed, especially useful during material setup or manual alignment.

````
---

## 13. Alert Dialogs

- Custom modals (`.alert-box`) for system messages.
- Include confirmation buttons (`btAlert`).
- Used for notifications, confirmations, or critical errors.

---

## 📷 Screenshot

![UI Screenshot](https://github.com/marco-f/HL/blob/main/IMG/ss.png)

---

## 📌 Notes

- All functions are accessible via browser, no installation required.
- Interface supports mouse, keyboard, and scripting input.
- Compatible with GRBL controllers.

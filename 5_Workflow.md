# Workflow – Using the HobbyLaser Web App

This guide describes the **complete workflow** inside the **HobbyLaser (HL)** web app — from the initial safety disclaimer to generating and streaming G-code to GRBL.

---

## 1. Access and Disclaimer

When opening the app (`index.html`), a **safety disclaimer** appears:

> ⚠️ **A CNC OR A LASER ARE NOT TOYS!**  
> Using a CNC or laser without proper training can cause serious injury or blindness.

Please read the official safety classification page:  
👉 [Laser Safety Facts – Laser Classes](https://www.lasersafetyfacts.com/laserclasses.html)

After acknowledging, click **“OK”** to enter the main interface (`main.html`).  
If the browser is not **Google Chrome Desktop**, a compatibility message will appear.

---

## 2. Main Interface (`main.html`)

### Structure
- **Top bar**:  
  - HobbyLaser logo  
  - *Refresh* button  
  - GitHub logo → opens the [official HL wiki](https://github.com/marco-f/HL/wiki/Home)
- **Work area (_2D_)**:  
  Loaded from `rend.html`, includes the **drawing canvas**, rulers, and coordinate display.  
- **Integrated ACE editor**:  
  Used to write JavaScript/HLScript functions to generate or modify geometry.  
  - Open via `OpenTA`
  - Execute with **Ctrl + Enter**
- **Console log (footer)**:  
  Displays system messages, errors, and generated G-code in real time.  
- **G-code Generator panel**:  
  A modal window for conversion and parameter setup.

---

## 3. Drawing Area and Tools (`rend.html`)

### Canvas and Grid
- Managed by **fabric.js**.  
- An automatic **millimeter grid** with snap-to-grid functionality.  
- **Rulers and crosshair cursor** show live X/Y coordinates.

### Interactive Guides
- Click the top-left button to create **horizontal and vertical guide lines**.  
- Guides can be moved, displaying precise millimeter coordinates.

### Work Area
- `setWorkArea()` defines the workspace limits with dashed lines.  
- Resize by dragging the lower-right corner (cyan circle).  
- Dimensions update in real time in the footer.

---

## 4. Creating and Editing Objects

This section describes the available object creation and manipulation tools integrated in the HobbyLaser app.

---

### ✏️ Vector Drawing

HobbyLaser provides a native **vector design environment** built on `fabric.js`.  
You can draw paths and shapes directly on the canvas using dedicated commands or the script editor.

#### `addPOLYLINE()`
Creates open or closed polyline paths point-by-point.  
While active, the mouse and keyboard become drawing tools for precise node placement.

**Workflow:**
1. Activate polyline mode → `addPOLYLINE()`
2. Click to place vertices; press **Shift + C** to clear or **Shift + E** to exit.
3. The resulting path can be converted into a G-code outline.

**Shortcuts:**
| Keys | Action |
|------|---------|
| **Shift + A / D** | Add / Delete selected point |
| **Shift + U / R** | Undo / Redo point operations |
| **Shift + Q** | Convert quadratic to cubic curve |
| **Esc** | Cancel drawing |
| **Shift + E** | End drawing mode and save |

---

#### `addPOLYGON()`
Creates **regular polygons** (triangles, pentagons, gears, etc.) by specifying segment count, center, and radius.  
Useful for generating calibration shapes, engraving outlines, or structured templates.

**Example:**
```js
POLYGON(6, 50, 50, 25)   // Hexagon with center at (50,50) and radius 25 mm
```
The resulting object is fully editable and can be scaled or combined with other shapes before conversion to G-code.

---

#### `addTEXT()`
Allows text insertion using any installed vector font.  
Text objects are converted into vector outlines compatible with cutting or engraving modes.

**Features:**
- Supports system or embedded fonts (`Roboto`, `Matrix`, etc.)
- Adjustable **font size**, **position**, and **rotation**
- Can be grouped with other paths for composite engraving

**Example:**
```js
TEXT("HobbyLaser", 20, 40, {font: "Roboto-Black", size: 12})
```

---

### 🖼️ Image Import and Processing

The app supports raster image workflows for **engraving or tracing**.

#### Importing
- Drag & drop an image file (PNG, JPG, BMP)  
- Or use the dedicated import function to load via the file input

#### Converting to Vector
Images can be converted into vector paths using **potrace.js**, producing curves suitable for cutting or outline engraving.

#### Raster Engraving
When using **image mode** in the G-code generator:
- Each pixel is translated into laser power modulation (PWM)
- Adjustable density via `rowsPerMM`
- Supports grayscale and dithered engraving

---

### ⚙️ Manipulation and Editing

All created or imported objects can be manipulated on the canvas:
- **Move, rotate, scale, align** multiple elements
- **Group / ungroup** for combined operations
- **Snap-to-grid** ensures millimeter-accurate placement
- Dynamic rulers update coordinate feedback in real time

---

> 💡 **Tip:** Combine vector paths, polygons, text, and raster images within the same workspace before generating a unified G-code output.

---

## 5. G-code Generation (`.nc`)

Open the **GCODE GENERATOR** panel to convert your project to GRBL-compatible code.

### Modes
- **Cutter** – vector cutting  
- **Infill** – vector filling  
- **Image** – raster engraving

### Parameters

| Parameter | Description |
|------------|-------------|
| **min POWER (%) / max POWER (%)** | PWM min/max laser power |
| **speed TRAVEL / speed LASER** | Travel and cutting speeds |
| **n° PASS** | Number of passes |
| **rowsPerMM** | Raster line density |
| **Z-AXIS / Z-MAX** | Z-axis motion between passes |
| **Air Assist** | Enable/disable airflow |
| **Acc. (mm/s²)** | Motion acceleration |

Click **“toGCODE → create”** to generate the `.nc` file.  
Output appears in the console and can be previewed in 3D (via `three.js/gcode-model.js`).

---

## 6. Streaming to GRBL

### Steps
1. **Select** an object already converted to G-code.  
2. View the **preview** path.  
3. **Connect** to the GRBL controller (serial/USB).  
4. **Start streaming** the G-code:  
   - Real-time execution status and position are displayed.  
   - GRBL logs and responses appear in the console.

---

## 7. Integrated Editor (ACE)

You can create geometry via JavaScript:

```js
POLYLINE("M10 10 L40 10 L40 40 L10 40 Z").nc
```

Or define custom functions:

```js
function simpleGear(teeth, radius, hTooth) {
  // Generates a parametric gear
}
simpleGear(15, 20, 4).nc
```

Run code with **Ctrl + Enter** to update the canvas.

---

## 8. Console and Log

The console displays color-coded messages with timestamps:  
`log`, `warn`, `info`, `error`, and `gcode` outputs.

- Up to 200 lines buffered.  
- Updates every 200 ms.  
- `< Clear Log >` resets the console.

---

## 9. Summary Workflow

1. **Start →** Accept disclaimer.  
2. **Design →** Create or import geometry.  
3. **Set Parameters →** Define laser settings.  
4. **G-code →** Generate and save or stream.  
5. **Stream →** Execute via GRBL and monitor progress.  
6. **Review →** Check logs and results.

---

## 🔧 Troubleshooting

| Issue | Cause / Solution |
|--------|------------------|
| G-code not generated | Check that a valid path/object is selected before conversion. |
| Canvas lag or misalignment | Reduce zoom or clear unused guides. |
| GRBL connection fails | Ensure the correct serial port and baud rate (115200) are used. |
| Nothing visible after launch | App requires Chrome Desktop – not supported on mobile browsers. |

---

## 🔗 Related Wiki Pages
- [Home](../1_Home)
- [Installation Guide](../2_Installation-Guide)
- [Drawing Interface](../3_Drawing-Interface)
- [G-code Generation](../4_Gcode-Generation)

---

**Author:** [marco-f](https://github.com/marco-f)  
**Project:** [HobbyLaser (HL)](https://github.com/marco-f/HL)



# HobbyLaser Cheat Sheet

---
````markdown
## General Shortcuts

| Shortcut          | Action                                            |
|-------------------|---------------------------------------------------|
| `Ctrl + Delete`   | Clear canvas and remove loaded images             |
| `Ctrl + I`        | Open file input dialog (import files)             |
| `Ctrl + +`        | Zoom in (decrease zoom level)                     |
| `Ctrl + -`        | Zoom out (increase zoom level)                    |
| `Ctrl + R`        | Reset zoom to 100%                                |
| `Ctrl + M`        | Reset camera position (3D view)                   |
| `Ctrl + G`        | Remove all interactive guides from canvas         |

---

## Import File Formats (via `Ctrl + I`)

| Extension       | Usage                                                |
|-----------------|------------------------------------------------------|
| `.png`, `.jpg`  | Raster images (`IMAGE()` command)                    |
| `.svg`          | Parsed as vector `POLYLINE(...)`                     |
| `.dxf`          | Converted to SVG-like `POLYLINE(...)`                |
| `.gcode`, `.nc` | Processed and streamed directly                      |

---

## Drawing Tools Shortcuts

| Shortcut          | Action                                             |
|-------------------|----------------------------------------------------|
| `Alt + A`         | Activate Polyline drawing mode                     |
| `Alt + S`         | Insert default polygon (20 sides)                  |
| `Alt + D`         | Insert default text ('roboto_b', size 24)          |

---

## Polyline Mode Controls

| Shortcut          | Action                                             |
|-------------------|----------------------------------------------------|
| `Shift + E`       | Exit interactive mode, auto-insert `addPOLYLINE()` |
| `Shift + C`       | Clear current path                                 |
| `Shift + U`       | Undo last edit                                     |
| `Shift + R`       | Redo last undone edit                              |
| `Shift + A`       | Duplicate selected point                           |
| `Shift + D`       | Delete selected point (smart merge)                |
| `Shift + Q`       | Convert quadratic point to cubic (`C` type)        |

---

## Polygon Helper

```js
POLYGON(sides, centerX, centerY, radius)
```

- Defaults: `sides=20`, `centerX=20`, `centerY=20`, `radius=20`

Example:

```js
POLYGON(6, 50, 50, 30) // hexagon radius 30 at (50,50)
```

---

## Text Tool

```js
TEXT(fontName, fontSize, x, y, string)
```

- Defaults: `'roboto_b'`, `24`, `0`, `0`, `'Text'`

Example:

```js
TEXT('roboto_b', 48, 30, 30, 'hello')
```

---

## Fonts Available

- `roboto_b` (Roboto Bold)  
- `roboto_r` (Roboto Regular)  
- `open_sans` (Open Sans)  
- `courier_new` (Courier New)  
- `times_new_roman` (Times New Roman)  

---

## Cutting Order for Text

- Letter holes (interiors) cut **before** outer contours for clean results.

---

## Transformations

| Function               | Description                                      |
|------------------------|--------------------------------------------------|
| `translate(dx, dy)`    | Move path by dx, dy                              |
| `rotate(angle)`        | Rotate path by angle (radians) around `[cx, cy]` |
| `scale(sx, sy)`        | Scale path relative to `[cx, cy]`                |
| `mirror(axis)`         | Mirror path across `'x'`, `'y'`, or `'xy'`       |
| `skew(axis, angle)`    | Skew path along `'X'` or `'Y'` axis by angle     |
| `offset(dist)`         | Create parallel offset path at distance dist     |
| `tab(size, n)`         | Create n microjunction tabs of width size        |

---

## Boolean Path Operations

| Function                     | Description                                |
|------------------------------|--------------------------------------------|
| `union(pathA, pathB, ...)`   | Merge paths into one shape                 |
| `intersection(pathA, pathB)` | Extract overlapping region                 |
| `difference(pathA, pathB)`   | Subtract pathB from pathA                  |
| `xor(pathA, pathB)`          | Symmetric difference of paths              |
| `cente(pathA, pathB, ...)`  | Center pathA relative to pathB              |

Example:

```js
let a = POLYGON(20, 30, 30, 20)
let b = POLYGON(8, 50, 50, 20)
union(a, b)
```

---

## Raster Image Import & Processing

Import via hidden input (`Ctrl + I`):

```js
// Import image, max dimension 200, at (50,50), no rotation or flip
IMAGE(size=200, gamma=0, x=50, y=50, rot=0, flip='')
```

### Image Methods (chainable):

| Method            | Description                              | Example           |
|-------------------|------------------------------------------|-------------------|
| `.vector(level)`  | Binarize at threshold level (0-255)      | `.vector(35)`     |
| `.dit(method)`    | Apply dithering (e.g., 'floyd atkinson') | `.dit()`          |
| `.half(method)`   | Apply halftone mode                      | `.half()`         |
| `.cutter()`       | Crop to resizable rectangle              | `.cutter()`       |

Example chain:

```js
IMAGE(100, 0, 10, 10, 0, '').dit()
```

---

## Vectorizing Raster Images

```js
// Trace edges at threshold 40 and render vector paths
IMAGE(100, 0, 10, 10, 0, '').vector(40)
```

Returns paths accessible as `PV['p_<n>']`.

---
````
## Run Script

- Press `Ctrl + Enter` to execute all code in the scripting panel and render.

---

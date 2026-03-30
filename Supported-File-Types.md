# Supported file types

Mini-PLM accepts any file type for upload and revision tracking. The formats below also get in-browser previews, no external software needed.

---

## 3D and mechanical

| Extension | Preview | Notes |
|---|---|---|
| `.stl` | Yes, interactive 3D viewer | Rotate, zoom, pan. Rendered with Three.js. |
| `.step` / `.stp` | Yes, interactive 3D viewer | Same 3D viewer as STL. |
| `.dxf` | Yes, interactive 3D viewer | 2D/3D DXF files. |

Mouse controls: left-click drag to rotate, scroll to zoom, right-click drag to pan. Grid floor for spatial reference.

<!-- TODO: Add screenshot of the 3D viewer with an STL file loaded -->
<!-- ![3D Viewer](images/3d-viewer.png) -->

---

## Electronics

| Extension | Preview | Notes |
|---|---|---|
| `.kicad_sch` | Upload only | KiCad schematic source files. Tracked and versioned. |
| `.kicad_pcb` | Upload only | KiCad PCB layout files. Tracked and versioned. |
| `.gbr` / `.gerber` | Upload only | Gerber manufacturing files. Qty and price tracking enabled. |

**Tip:** For KiCad projects, upload the `.kicad_sch` as the parent file and attach a PDF export as a child file for previewable schematics. Same idea for STEP exports of the PCB board for 3D preview.

---

## Documents

| Extension | Preview | Notes |
|---|---|---|
| `.pdf` | Yes, embedded viewer | Full-page, scrollable, zoomable. |
| `.md` / `.markdown` | Yes, rendered markdown | GFM support: tables, code blocks, links, lists, blockquotes. |
| `.doc` / `.docx` | Download only | Shows file metadata and a download link. |

---

## Data and spreadsheets

| Extension | Preview | Notes |
|---|---|---|
| `.csv` | Yes, table viewer | Parsed and displayed as a table. |
| `.xls` / `.xlsx` | Yes, spreadsheet viewer | Excel files rendered as tables in-browser. |

---

## Code and firmware

| Extension | Preview |
|---|---|
| `.js` | Syntax highlighted (JavaScript) |
| `.py` | Syntax highlighted (Python) |
| `.cpp` | Syntax highlighted (C++) |
| `.java` | Syntax highlighted (Java) |
| `.ts` | Syntax highlighted (TypeScript) |
| `.ino` | Syntax highlighted (Arduino) |

Code files are displayed with syntax highlighting in a dark-themed viewer.

---

## Images

| Extension | Preview |
|---|---|
| `.png` | Image viewer |
| `.jpg` / `.jpeg` | Image viewer |
| `.gif` | Image viewer (animated GIFs play) |

---

## Everything else

Any file not listed above can still be uploaded, versioned, and organized. The preview panel shows file metadata (name, type, size, upload date) and a download link.

---

## Quantity and price tracking

These extensions automatically show Qty and Price badges in the file browser, since they typically represent physical parts with manufacturing costs:

`dxf`, `step`, `stp`, `stl`, `kicad_sch`, `gbr`, `gerber`, `kicad_pcb`

Click the badges to set quantity and per-unit price.

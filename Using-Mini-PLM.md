# Using Mini-PLM

This page walks through the main workflows: creating a product, organizing files into iterations and stages, previewing them, and tracking revisions.

---

## The workspace

After logging in, you'll see the main workspace:

<!-- TODO: Add annotated screenshot of the full workspace -->
<!-- ![Workspace Overview](images/workspace-annotated.png) -->

- **Product selector** (top-left) lets you switch between products or create a new one with the + button.
- **Toolbar** (top-right) has icons for adding 💿 iterations, ⛩ stages, uploading files, toggling views, and opening the BOM view.
- **File browser** (left panel) lists your iterations and stages as expandable containers, with files inside each.
- **Preview panel** (right panel) shows the selected file with an in-browser preview.
- **Expand control** (top right of the preview, BOM and Traceability views) collapses the left panel so the content takes the whole window. Click it again to bring the panel back. It sits in the same corner in all three views.

The left panel is draggable, and its width is shared across Files, BOM and Traceability. Set it once and it stays put when you switch views.

---

## Core concepts

Three things to understand before you start:

| Concept | Icon | What it is |
|---|---|---|
| **Product** | — | A top-level project. Contains iterations and stages. |
| **Iteration** | 💿 | A rapid development cycle. This is where you do work: upload designs, code, test reports. Think of it as a sprint. |
| **Stage** | ⛩ | A formal review checkpoint. Consolidate findings, assess readiness, make go/no-go decisions. |

Files always live inside a container (either an iteration or a stage). Select a container first, then upload files into it.

---

## Creating a product

1. Click the + button next to the product selector.
2. Type a name (e.g., "Solar Mill Controller" or "ESP32 Smartwatch").
3. The product is created and selected. It starts empty.

---

## Adding iterations and stages

With a product selected:

- Click the 💿 disc icon in the toolbar to add an iteration. They're auto-numbered: I1, I2, I3, etc.
- Click the ⛩ torii gate icon to add a stage. Labeled S1, S2, etc.

Both appear in the file browser on the left. Click one to select it as your active container for file uploads.

To delete a container, right-click it. This only works if it's empty.

---

## Uploading files

1. Select a container (click an iteration or stage in the file browser).
2. Click the upload icon in the toolbar.
3. Pick your file. Any file type works.

If you upload a file with the **same filename** as one that already exists in that container, Mini-PLM creates a new revision instead of a duplicate. The revision selector in the preview panel lets you flip between versions.

---

## Previewing files

Click any file to see its preview. Mini-PLM renders these directly in the browser:

| Format | Preview |
|---|---|
| STL, STEP/STP, DXF | Interactive 3D viewer (rotate, zoom, pan) |
| PDF | Embedded PDF viewer |
| PNG, JPG, GIF | Image viewer |
| Markdown (.md) | Rendered with tables, code blocks, links |
| Code (.js, .py, .cpp, .java, .ts, .ino) | Syntax-highlighted code viewer |
| CSV | Table viewer |
| Excel (.xls, .xlsx) | Spreadsheet viewer |


→ [Full list of supported file types](Supported-File-Types)

---

## Traceability matrix

Click the matrix icon in the toolbar to open the traceability view for the selected container. It indexes markdown you've written and tagged (requirements, architecture, risks, specs, tests) into a lineage graph, and colors each item green, yellow, or red depending on whether it traces through to a passing test.

This is covered in full — the UI, the status logic, and exactly how to write docs it can index — on its own page: → [Traceability Matrix](Traceability-Matrix)

---

## Revision control

Every file is automatically versioned:

- First upload = v1.0
- Same filename uploaded again (same container) = v2.0, v3.0, etc.
- Each revision stores a change description so you know what was different.

The revision selector appears above the file preview. Pick any version to see it.

<!-- TODO: Add screenshot of the revision selector dropdown -->
<!-- ![Revision Selector](images/revision-selector.png) -->

---

## File status

Each file has a status:

| Status | Meaning |
|---|---|
| In-Work | Being actively developed. Default for new uploads. |
| Review | Ready for review. |
| Released | Approved and finalized for this iteration/stage. |

Change it by clicking the status dropdown in the file list. Saves immediately.

---

## Quantity and price tracking

For hardware-relevant files (DXF, STEP, STP, STL, KiCad schematics, Gerber), Mini-PLM shows Qty and Price badges next to the filename.

- Click the Qty badge to set how many units are needed.
- Click the Price badge to set the per-unit cost.

These can also be added by right clicking on the file.

---

## BOM view (Dynamic Iterative BOM)

Click the BOM icon in the toolbar to open the bill of materials for whichever iteration or stage is selected. It's computed live from the files in that container. There's no separate BOM to maintain by hand.

Two kinds of files feed it:

- **Hardware files** (DXF, STEP/STP, STL, KiCad schematic/PCB, Gerber) contribute one line each, using their Qty/Price badges.
- **Uploaded spreadsheets** (.xls, .xlsx, .csv) contribute one line per row. Mini-PLM scans the sheet for a header row containing a component-ish column and a quantity or price column — it doesn't assume row 1 is the header, so a real export with a title block above the table still parses correctly. Sheets with no recognisable BOM table (a test protocol, a spec sheet) are skipped and reported in the panel.

Every line lands in one of three categories — Electronics, Mechanical, Misc — either from the spreadsheet's own Category column (if it has one) or from a dropdown you can set per file. The left panel lets you view everything combined or filter down to one or more categories, each with its own subtotal; the container total sits in the card at the bottom right, along with a warning if any line is missing a price.

**Export BOM as CSV** in that same card exports every line (ignoring the current filter) as a CSV named after the product and container.

---

## Parent-child file relationships

Some files belong together. A KiCad schematic might have a STEP export for 3D preview, or a DXF cut file might have a PDF drawing as reference.

To attach a child file: right-click the parent file in the file browser, select "Upload Child File," and pick the file. Child files appear nested under their parent.

---

## Moving and copying between containers

Right-click a file or a folder and choose **Copy to iteration/stage…** or **Move to iteration/stage…**, then pick the destination. Folders carry their whole subtree with them, nesting intact.

Copy leaves the original where it is; move does not. Either way the file keeps its revision history.

---

## Right-click context menu

Right-clicking a **file** opens:

| Option | What it does |
|---|---|
| Upload Revision | Upload a new version of this file |
| Upload File | Attach a related child file under this one |
| Download | Download the selected revision |
| Copy to iteration/stage… | Copy it into another container, leaving the original |
| Move to iteration/stage… | Move it into another container |
| Rename | Rename the file |
| Set Quantity | Set part quantity (hardware files only) |
| Set Price | Set per-unit cost (hardware files only) |
| Remove | Delete the file and its children |

Right-clicking a **folder** opens:

| Option | What it does |
|---|---|
| Download as Zip | Download the folder and everything under it |
| Upload File Here | Upload straight into this folder |
| New Subfolder | Create a folder inside it |
| Copy to iteration/stage… | Copy the folder and its subtree into another container |
| Move to iteration/stage… | Move the folder and its subtree |
| Rename | Rename the folder |
| Delete Folder | Delete it, with confirmation if it isn't empty |

Quantity and price options are hidden for source, text and document files, which are never manufacturable parts.

---

## A typical workflow

**1. Start a product.**
Create it and add your first iteration (💿 I1).

**2. Upload early work into I1.**
POC firmware, initial CAD sketches, a basic schematic, test notes.

**3. Iterate.**
Add I2 and I3 as the design evolves. Upload new revisions of the same files. Mini-PLM tracks the version history automatically.

**4. Stage gate review.**
Add ⛩ S1. Upload your consolidated review docs: a revision report, aggregated test results, updated roadmap. Mark them as Released once approved.

**5. Repeat through S2, S3.**
Each stage gate is a decision point: advance, rework, or pivot.

What that review document should actually contain — participants including a reviewer who is independent of the work and familiar with it, the decision itself, actions raised — is set out in → [The IIL methodology → What a gate produces](The-IIL-Methodology#-torii-gate-stages-s).

**6. Production release.**
Your final stage gate (⛩ S3) holds the approved production files. Ready for manufacturing.

---

## User management

The admin account (created during setup) can register additional users. All authenticated users can create products, upload files, and manage iterations/stages. Authentication is session-based with CSRF protection.

---

## Navigation tips

- Click a file to preview it. The preview panel updates instantly.
- The divider between the file browser and preview panel is draggable.
- The eye icon in the toolbar toggles between view layouts.

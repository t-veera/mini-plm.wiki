# Roadmap

Mini-PLM is under active development. This page tracks what's shipped, what's being worked on, and what's coming next.

---

## The next five milestones

In build order. Each one is finished before the next starts.

### 1. Fix Dashboard 3 — Traceability Matrix

**Doc-type detection coverage.** Document types are detected from the filename. Real-world names routinely miss the keyword set and land as unmatched, so the document uploads and previews fine but never reaches the matrix. Broaden the keywords, make deliberate exclusions explicit, and surface unmatched files in the UI rather than only in the server log.

**Edge connections and link parsing.** Documents that index correctly but produce no connections between them, leaving nodes with no lineage. Improve reference detection across both markdown and spreadsheets. Manual linking is the fallback and is now quick (search, then click or press Enter), so what remains is getting the parser to infer more of these unaided.

### 2. Complete Dashboard 4 — Release Gate Control

**KPI view.** Iteration-level metrics tracked across the lifecycle. Time per iteration, cost delta, defects per stage, readiness scores at gate reviews.

**Requirement-defect signal.** Count invalid exit criteria across gates, so a team writing unsourced criteria sees a requirements problem instead of diagnosing it as an engineering one. Implemented as a `REQDEF` trace-node prefix in the existing parser rather than a new model or a gate form — the count is then a query over the same graph everything else already uses.

### 3. Update Dashboard 2 — BOM

**Editable BOM columns.** Edit quantity and price inline in the BOM table, and show or hide columns. Quantity and price are currently set from the file list's right-click menu.

**Row-level BOM overrides.** Re-bin an individual spreadsheet row without changing the whole sheet. Rows currently follow the sheet's Category column, and the file-level category is editable from the BOM table.

**Stage roll-up in the BOM.** A stage gate totalling the iterations that feed into it. The BOM is iteration-scoped today.

### 4. KiCad and Fusion 360 plugins

**KiCad plugin (Python).** Auth dialog, product and iteration picker, upload to `/api/files/`, packaged as a PCM add-on so it installs through KiCad's plugin manager.

**Fusion 360 add-in.** Auth dialog, product and iteration picker, `.f3d` and `.step` export, upload to `/api/files/`.

### 5. Claude MCP server

**MCP server for mini-plm.** Query traceability and gate status from Claude. Not started — in the backlog, design not yet scoped.

---

## Later / unscheduled

Wanted, but not blocking the sequence above.

**File sorting.** Sort controls by name, type, date, and status within folders and iterations. Folder organisation itself is already done.

**Theme-aware 3D and CAD viewers.** The KiCad and Three.js canvases keep their own palettes and don't follow light/dark yet.

**ARM image builds.** For Oracle Cloud Always Free and Apple Silicon dev machines.

**Search and filtering.** Search across files. Filter by status, file type, or date range within a product.

**Export and reporting.** Generate PDF reports from stage gate reviews. Export BOM data to CSV/Excel.

**Role-based access control.** Finer-grained permissions beyond admin/non-admin. Read-only for stakeholders, edit access for engineers.

---

## Done

- Full-width toggle: collapse the left panel from the top right of the Files, BOM or Traceability view, and restore it from the same place
- Manual traceability links by search: find an item by ID or title and link it by click, or by ↑ ↓ and Enter; hand-drawn links render dashed
- Readable matrix connectors: they persist when a card is clicked so a link can be followed by scrolling, two documents naming each other draw one line instead of two, and backward links no longer loop across the canvas
- Copy and move across iterations and stages, including whole folder subtrees
- Automatic revision control
- BOM view with DXF and child file linking
- Markdown preview with revision switching
- 3D preview for STL, STEP, DXF
- In-browser preview for PDF, images, code, CSV, Excel
- IIL methodology structure with iterations (I1, I2, I3...) and stage gates (S1, S2, S3)
- File status tracking: In-Work, Review, Released
- Quantity and price tracking on hardware file types
- Parent-child file relationships
- File moving between containers
- Session-based authentication with CSRF protection
- Setup wizard for first-run admin account creation
- Multi-user support (admin can register additional users)
- Platform-specific install scripts for Linux, macOS, Windows, and Synology NAS
- CI/CD pipeline via GitHub Actions building to GHCR
- Demo environment with seeded e-reader project running I1 through S3
- Traceability matrix: indexes uploaded PRD, architecture, risk, spec, verification and validation docs into a lineage graph, with green/yellow/red status, column presets, filters, search, and a node inspector
- Dynamic BOM: computed per iteration/stage from hardware files and uploaded BOM spreadsheets, split into Electronics/Mechanical/Misc, with CSV export
- KiCad schematic and PCB preview: rendered in-browser from the file itself, with pan, zoom and fit, and no server-side conversion
- File organisation into folders: create, rename, move, and nest folders, drag-and-drop files and folders, and folder downloads
- Frontend refactor: `App.js` split from ~8000 lines into components (FileList, BOMViewer, KPI, file viewers, modals)
- Light and dark themes, switchable from the user menu and defaulting to the OS preference

---

## Feature requests

If something doesn't work the way you need it to, open an issue on [GitHub](https://github.com/t-veera/mini-plm/issues).

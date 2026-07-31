# Roadmap

Mini-PLM is under active development. This page tracks what's shipped, what's being worked on, and what's coming next.

---

## Done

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

---

## In progress

**KiCad preview.** Server-side `kicad-cli` conversion to PDF via a sidecar microservice container. Engineers upload `.kicad_pcb` as the source file and a STEP export as a child file for 3D preview. Conversion happens automatically on upload.

**File grouping and sorting.** Organise files within an iteration into folders, with sort controls by name, type, date, and status.

**Frontend refactor.** `App.js` is a monolith at around 8000 lines. Breaking it into components once auth and demo work stabilises.

**Traceability matrix & dynamic BOM polish.** Both are shipped and in use. Expect bug fixes as edge cases turn up in real projects.

---

## Next

**KPI view.** Iteration-level metrics tracked across the lifecycle. Time per iteration, cost delta, defects per stage, readiness scores at gate reviews.

**ARM image builds.** For Oracle Cloud Always Free and Apple Silicon dev machines.

**Search and filtering.** Search across files. Filter by status, file type, or date range within a product.

**Export and reporting.** Generate PDF reports from stage gate reviews. Export BOM data to CSV/Excel.

**Role-based access control.** Finer-grained permissions beyond admin/non-admin. Read-only for stakeholders, edit access for engineers.

---

## Feature requests

If something doesn't work the way you need it to, open an issue on [GitHub](https://github.com/t-veera/mini-plm/issues).

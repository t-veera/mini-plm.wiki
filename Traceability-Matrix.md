# Traceability Matrix

The traceability matrix is Mini-PLM's requirements-to-test lineage view. It reads the markdown you already upload into a stage or iteration and shows you where a requirement traces through to a test, and where it doesn't.

---

## What it shows

Every item you tag (a requirement, an architecture block, a risk, a spec, a test) becomes a card in one of six columns, in upstream-to-downstream order:

| Column | Doc type |
|---|---|
| Requirements | PRD |
| Architecture | ARCH |
| Risks | RISK |
| Specs | SRS |
| Verification | VERIF |
| Validation | VAL |

You can show anywhere from 2 to 6 of these columns at once. Toggle them in the left panel. They always stay in upstream to downstream order, no matter what order you check them in.

**Status colors** are computed live, for whichever container (iteration or stage) you're viewing:

- 🟢 **Green.** A complete chain downstream, ending in a test marked PASS.
- 🟡 **Yellow.** Declared but not finished. Either there's no passing test yet, or the only passing test comes from an earlier container than the item itself (the item changed since it was last tested).
- 🔴 **Red.** Broken. An orphan (nothing above or below it where something should be), or anything upstream of a failing test.

**Filters:** All, Errors only (hides green), or Unmitigated risks (risk items with no test anywhere downstream, regardless of color). You can also filter by subsystem, or search by tag, title, or subsystem.

**Connectors:** hover a card to trace its direct parents and children. Click to pin them, so the lines stay while you scroll to wherever a link lands. Moving the pointer away no longer erases what you were following. Two documents that each name the other draw one connector, not two, and a link pointing back across the columns is routed the short way round instead of looping over the canvas. Solid means the document declared it; dashed means someone drew it by hand.

**Node inspector:** click any card to open a side panel with its details, upstream and downstream lineage, the raw source excerpt, and the full source document rendered inline. Close it with the × in its corner, by pressing **Escape**, or by clicking any empty space on the canvas.

**Link to…** at the bottom of the inspector links the open item to any other. Type part of an ID or title, then click a result or drive the list with **↑ ↓ and Enter**. The picked item becomes downstream of the open one; to go the other way, open the other item instead. Items already linked to this one are left out of the results. Hand-drawn links can be removed again from the Upstream and Downstream lists just above.

---

## Writing documents the matrix can read

The matrix doesn't invent structure. It reads IDs and references you write yourself, in ordinary markdown. A doc written this way gets indexed automatically, no configuration needed.

### 1. Name the file so its type is obvious

The document type comes from the filename, matched case-insensitively:

| Type | Filename contains | Examples |
|------|-------------------|----------|
| PRD | `prd`, `product requirement` | `PRD.md`, `Product_Requirements.md` |
| ARCH | `architecture`, `sys_arch` | `Architecture.md`, `sys_arch.md` |
| RISK | `fmea`, `risk`, `hazard` | `FMEA.md`, `Risk_Register.md` |
| SRS | `srs`, `spec`, `requirement` | `001_Requirements.md`, `SRS.md` |
| VERIF | `verif`, `test_protocol`, `test_plan`, `test_case`, `acceptance` | `001_Test_Protocol.md` |
| VAL | `validation`, `val` | `Validation_Report.md` |

More specific wins: `verification_spec.md` is VERIF, not SRS. A filename matching none of these is skipped entirely. That's how `README.md` and meeting notes stay out of the matrix.

A bare `Requirements.md` is an SRS, not a PRD. Only an explicit `prd` or "product requirement" makes a PRD. A project usually has one PRD and a fuller requirements spec, and they shouldn't fight over the same slot.

### 2. Give every item an ID, at the start of its line

An ID is recognised when it sits at the head of a line: after a heading marker, a bullet, a number, or bold, or in the first column of a table.

```markdown
### VER-ELE-09 — Rail minimum under refresh   <- declares VER-ELE-09
- **SRS-ELE-01** SDMMC remap, trace lengths   <- declares SRS-ELE-01
| PRD-SYS-03 | 30-day battery life | Must |   <- declares PRD-SYS-03

The rail test (see VER-ELE-09) is run twice.  <- mentions it, declares nothing
```

**Recognised prefixes:** `PRD` `R` `REQ` `FR` `NFR` `AC` `REQDEF`, `BLOCK` `IFACE` `ARCH` `ARC`, `RISK` `RSK` `HAZ`, `SRS` `SR`, `TC` `T` `TEST` `TST`, `VER` `VERIF`, `VAL`, `G` `OQ`.

`REQDEF` marks a **requirement defect** — a requirement or exit criterion that turned out to be wrong rather than unmet. Write it in the document that carries the defective item, which is usually the PRD or the SRS; it indexes as a requirements-level item wherever it sits. An open defect has nothing below it, so the matrix shows it 🔴 red until you link it to the corrected test, at which point it follows that test like anything else.

**Use the subsystem-scoped form for new documents:** prefix, a 2–5 letter subsystem code, then the number.

```
PRD-SYS-03    BLOCK-ELE-02    IFACE-ELE-02    RISK-ELE-04
SRS-ELE-01    VER-ELE-09      VAL-SYS-03
```

It tells you what the item is and which subsystem owns it without opening anything, and it partitions the numbering by construction — `SRS-ELE-01` and `SRS-FW-01` are separate runs, so two people specifying different subsystems never collide.

The subsystem segment is a naming convention, not a data field. The matrix's subsystem filter reads a *Subsystem / Module / Component / Area* column, or `Subsystem: display` on the item's line — never the letters inside the ID.

**The flat form still parses.** `R001`, `REQ-01`, `SRS-301`, `T01`, `RSK-014` — prefix followed by 1–4 digits, hyphen optional — all index exactly as before, and nothing needs renumbering. It's simply no longer the form to reach for on new work. If you are staying on it, give each section its own hundred block (`SRS-1xx` hardware, `SRS-2xx` software, `SRS-3xx` performance) so that adding a requirement later never renumbers anything downstream. `R001`, `R-001`, and `r1` are the same item either way, as are `PRD-SYS-03` and `PRD-SYS-3`.

A prefix that names a kind overrides the document it sits in. `RSK-014` inside `PRD.md` is indexed as a RISK, not a PRD item, so a risk register can live inside a larger doc. The kind-naming prefixes are `ARCH`/`ARC`, `RISK`/`RSK`/`HAZ`, `SRS`/`SR`, `TC`/`T`/`TEST`/`TST`/`VER`/`VERIF`, `VAL`, and `REQDEF`.

**Prefixes with no inherent kind:** `PRD` `R` `REQ` `FR` `NFR` `AC` `BLOCK` `IFACE` `G` `OQ` take the type of the document they're written in. A `BLOCK-ELE-02` in an architecture doc indexes as ARCH, which is where it belongs. The same rule cuts the other way and is worth knowing: **`PRD-SYS-03` written inside an SRS indexes as SRS**, not as a requirement — put your PRD items in the PRD.

`FR` and `NFR` are the same thing to the parser. There's no non-functional handling behind the name, so pick whichever your team already writes and stay consistent rather than treating the choice as meaningful. `AC` behaves identically.

Those three need a stricter number form than the rest, because `FR4` is PCB laminate and `AC` is a supply rail, and neither should quietly become a requirement. Write `FR-014`, `FR-SYS-01` or `FR-I2-014`. Bare `FR4`, single-digit `FR-4`, and the glued `FR-SYS01` are all ignored on purpose.

`V` is not a valid prefix, since it's too easily confused with version markers like `V1`/`V2`. Hardware tokens like `GPIO15`, `ESP32`, `TP4056` never match, since the digits have to follow the prefix immediately.

### 3. Link items with words you already write

A reference makes an edge from the item named to the item you're writing, always pointing upstream to local:

```markdown
**ARCH-201** — Processing Unit
**Satisfies:** SRS-101, SRS-102

### T01 — Cold Boot Time
**Verifies:** SRS-301

- **SRS-12** Partial refresh controller. Satisfies ARCH-1. Mitigates RISK-04.
```

Recognised words: *satisfies, traces to, derived from, mitigates, addresses, verifies, validates, implements, covers, tests, refines, fulfils, parent, upstream*. A reference attaches to the most recently declared ID above it.

In a table, a column headed *Traces To*, *Parent*, *Upstream*, *Satisfies*, *Derived From*, or *Source* does the same for every row.

### 4. Optional columns the parser understands

- **ID / Tag / Ref**: where the item's ID lives (defaults to the first column).
- **Title / Description / Test / Hazard / Item / Name**: the item's title.
- **Status / Result / Verdict**: PASS/FAIL (also reads ✅/❌). Anything else, including "⬜ Pending", leaves the test with no result yet.
- **Subsystem / Module / Component / Area**: groups the item and drives the subsystem filter.

Outside a table, write `Subsystem: display` on the item's line.

### 5. What makes an item green

A full chain needs all links present:

```
PRD-01  ->  ARCH-201  ->  SRS-101  ->  T01 (PASS)
```

Miss any one and everything above it goes red. Architecture and spec items need something above them and below them. Tagging only your SRS and tests leaves the whole column red, since nothing upstream claims them.

### 6. Where documents live

Upload a doc into the stage or iteration it belongs to. **A container shows only the documents uploaded into it.** A doc type with nothing indexed where you're standing reads as an empty column.

There is deliberately no inheritance from earlier containers. An iteration's scope routinely diverges from the one before it, with requirements dropped or a different direction taken, so showing I2's requirements while you're viewing I3 would present superseded content as if it still applied. An empty column is the more honest answer: it says the document hasn't been uploaded here yet. To carry a document forward, upload it into the later container.

The continuous IIL order (I1 → I2 → I3 → S1 → I4...) still matters for status: a passing test older than the item it covers leaves that item yellow rather than green, because the item has changed since it was last verified.

Re-uploading the same filename creates a revision and reindexes automatically. Byte-identical re-uploads are skipped.

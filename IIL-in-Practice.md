## IIL in practice

This page walks through a concrete example of the Iterative Integration Loop applied to a real product, showing what files get created, what decisions get made, and how Mini-PLM organizes it all.

---

## Example: InkFrame, e-paper reader

InkFrame is an open-source, DRM-free, repairable e-paper reader that runs on a battery. It runs a fork of the CrossPoint firmware on an ESP32-S3-N16R8 driving a Waveshare 5.83-inch panel, with a custom carrier PCB, a five-way tactile switch, and TP4056 charging with an MT3608 boost stage.

This product spans firmware, electronics, and mechanical design, built by a small team with no PMO. Exactly the kind of cross-domain project IIL was built for.

Repo: [github.com/t-veera/inkframe-reader](https://github.com/t-veera/inkframe-reader) · 

---

## Stage 1: Concept and early prototyping

### 💿 I1: Proof of concept

Can a fork of CrossPoint run on the ESP32-S3 and drive the panel from battery power at all?

**Exit criterion:** none — I1 is the stated exception. Nothing has been built, so there is no prior verification test to declare against. I1 closes on its proof-of-concept outcome: the panel refreshes from battery, or it doesn't.

Files uploaded to I1:

| File | Type | Purpose |
| --- | --- | --- |
| `inkframe_poc.ino` | Firmware | CrossPoint fork bring-up on ESP32-S3-N16R8; basic e-ink refresh |
| `panel_power_test_data.csv` | Data | Refresh current draw across battery voltage levels |
| `1_PRD.md` | Docs | First pass at user needs, including an early draft of the 30-day battery-life requirement |

Outcome: Direct battery operation works, but the refresh current spike is the dominant draw. Power management needs its own design pass, not an afterthought.

---

### 💿 I2: Initial prototype

Move off the breadboard, add charging, name the power boundary as its own thing.

**Exit criterion:** `VER-ELE-03` — the carrier board charges from empty and boots the MCU off the boost stage, unassisted.

Files uploaded to I2:

| File | Type | Purpose |
| --- | --- | --- |
| `controller_v2.cpp` | Firmware | TP4056 charge management, MT3608 boost stage bring-up |
| `carrier_board_v1.kicad_sch` | Schematic | First custom carrier PCB |
| `2_SYS_ARCH.md` | Docs | `BLOCK-ELE-02` (power) and `IFACE-ELE-02` (battery-to-MCU rail, 3.3 V ±5%, 500 mA peak) defined |
| `3_RISK_FMEA.md` | Docs | `RISK-ELE-04` (refresh spike brown-out, RPN 72) and `RISK-ELE-01` (SDMMC signal integrity, RPN 80) opened against the interface |

Outcome: The interface and its risks are named before a single production board is ordered. That's also what makes the interface legible to the matrix: an architecture item with nothing below it — no risk, no spec — is an orphan, and shows 🔴 red until something downstream claims it. From I2 onward, `IFACE-ELE-02` has risks underneath it and stops reading as a dangling declaration.

---

### 💿 I3: Prototype refinement

Close the power chain on the bench.

**Exit criterion:** `VER-ELE-09` — rail minimum holds above 3.1 V through a refresh spike.

Files uploaded to I3:

| File | Type | Purpose |
| --- | --- | --- |
| `controller_v3.cpp` | Firmware | Brown-out watchdog addressing `RISK-ELE-04` |
| `4_SRS.md` | Docs | `SRS-ELE-01`: SDMMC remap and trace-length spec (final pin assignment left as `TBD`, pending socket confirmation) |
| `5_VERIFICATION.xlsx` | Test report | `VER-ELE-09`: rail minimum measured 3.18 V against a 3.1 V criterion. **PASS**, 2026-03-14 |
| `five_way_switch_mount.step` | Mechanical | Tactile switch housing, first pass |

Outcome: The thirty-day battery requirement is closed on the bench. Every test above `PRD-SYS-03` passes, honestly.

---

### ⛩ S1: Stage gate review

Should we invest in optimizing this for production?

Files uploaded to S1:

| File | Type | Purpose |
| --- | --- | --- |
| `s1_revision_report.pdf` | Review | Consolidated findings from I1 through I3 |
| `s1_risk_assessment.pdf` | Review | Status of `RISK-ELE-04` and `RISK-ELE-01` |
| `product_roadmap_v1.xlsx` | Planning | Timeline and resource plan for Stage 2 |

Decision: **Go.** Power chain verified end to end, architecture holds.

One thing this gate could not catch: `PRD-SYS-03` still carried no operating temperature range. Nothing in the chain below it had any reason to flag that yet, since it wasn't in scope, so nobody tested for it. That gap resurfaces after production. See below.

---

## Stage 2: Optimization and pre-production

### 💿 I4: Advanced prototype

Consolidate onto a production-intent board, bring cost down.

**Exit criterion:** `VER-ELE-12` — the consolidated board reproduces `VER-ELE-09`'s rail behaviour, with no dev boards in the loop.

Files uploaded to I4:

| File | Type | Purpose |
| --- | --- | --- |
| `controller_v4.cpp` | Firmware | Power management refinement |
| `carrier_board_v2.kicad_pcb` | PCB layout | Production-intent carrier board, fab-ready |
| `enclosure_v1.step` | Mechanical | Wall-mount enclosure, first pass |
| `bom_v1.xlsx` | BOM | Bill of materials with sourcing |

Outcome: Unit cost down from consolidating the breadboard plus breakout approach onto one board.

---

### 💿 I5: Feature optimization

**Exit criterion:** `VER-SYS-05` — 72 hours of continuous bench operation with no reset and no manual intervention.

Files uploaded to I5:

| File | Type | Purpose |
| --- | --- | --- |
| `controller_v5.cpp` | Firmware | Five-way switch UI polish, OTA update groundwork |
| `integration_test_log.csv` | Data | Multi-day continuous operation bench log |
| `ux_test_report.pdf` | Test report | Usability pass on the operator UI |

#### The exit criterion was wrong

`VER-SYS-05` failed twice. The unit reset at 41 hours on the first run and 53 on the second. Two failures against the same number, and the obvious reading was a firmware stability problem.

At ⛩ S2 the gate asked its required question before deciding anything: **is the exit criterion still valid?**

It wasn't. Nobody could say where 72 hours had come from. It had been written during I4 planning, and it measured *continuous* operation — but InkFrame is a wall-mounted reader that sleeps between page refreshes and never runs continuously for three days in any real use. The criterion was measuring a quantity the product doesn't have. The resets were real, and they were happening in a mode the device would never be in.

Not a pivot. A **requirement defect**: `REQDEF-SYS-01` — `VER-SYS-05` measured the wrong quantity and was never traced to a user need.

It gets logged against the requirement, in the document that carries it, not in the gate record. The gate record notes that the decision was made and points at the defect. That's the same principle as the gate record being one document rather than a form: minutes record that something happened and name the artifact; the artifact lives where the work lives. A defect belongs with the thing it's a defect in.

The corrected criterion measures the duty cycle the product actually has — 200 refresh cycles across 14 days at the real sleep-to-wake ratio, battery unaided. I5 re-ran against it and passed. The two earlier FAILs stay in the record against the old criterion: re-running a test appends a result column rather than overwriting one, so the history is visible and the rightmost column is the current verdict.

Worth sitting with: nothing was wrong with the device. Two rounds of firmware rework would have found nothing, because there was nothing to find. What was wrong was a number written in a planning meeting and never traced to anything.

Outcome: Stable multi-day bench operation. UI usable without instructions.

---

### ⛩ S2: Stage gate review

Ready for final production work?

**Exit-criterion validity:** `VER-SYS-05` invalid — measured continuous operation, a mode the product never enters. Requirement defect `REQDEF-SYS-01` raised against the criterion; corrected and re-run before this gate decided anything.

Decision: **Go.** Design meets performance and cost targets.

---

## Stage 3: Final optimization and production readiness

### 💿 I6: Platform migration

The S3 hardware revision puts the display and SD card on one shared SPI bus, and the schematic moves the shared MOSI/DIN line from GPIO14 (proven on the breadboard build) to GPIO13, which sits next to the octal PSRAM pin range.

**Exit criterion:** `VER-ELE-14` — display and SD card both enumerate on the shared SPI bus with DIN on GPIO13.

Files uploaded to I6:

| File | Type | Purpose |
| --- | --- | --- |
| `main_board_v2.kicad_sch` | Schematic | S3 revision: shared SPI bus, MOSI/DIN moved GPIO14 → GPIO13 |
| `3_RISK_FMEA.md` (revised) | Docs | `RISK-ELE-01` re-checked against the new routing |
| `display_shim.cpp` | Firmware | Display driver rebuilt on the proven GxEPD2 path |

Outcome: A named risk against the interface is what made this the first thing anyone checked, instead of a blank-panel mystery discovered after flashing hardware. The gate for this iteration was narrower on purpose: "compiles clean, shim built on the proven path," checked before anyone touched a board. One iteration was enough, because the change was smaller and better understood than the power work had been.

**A dormant stream is not a gap.** I5 and I6 contain no mechanical files at all. The enclosure was designed in I4 and isn't touched again until I7, because there was nothing it needed. Nobody invented mechanical work to keep the column occupied.

---

### 💿 I7: Release candidate

**Exit criterion:** `VER-SYS-07` — the version-locked build passes the full regression on the production layout, with nothing carried over from a dev board.

Files uploaded to I7:

| File | Type | Purpose |
| --- | --- | --- |
| `controller_release.cpp` | Firmware | Release candidate, version locked |
| `main_board_production.kicad_pcb` | PCB layout | Production Gerber-ready layout |
| `enclosure_production.step` | Mechanical | Final production CAD with tolerances |
| `assembly_manual.pdf` | Docs | Step-by-step assembly instructions |
| `qc_checklist.pdf` | Quality | QC checklist for manufacturing |

---

### ⛩ S3: Final stage gate review

Files uploaded to S3:

| File | Type | Purpose |
| --- | --- | --- |
| `s3_final_review.pdf` | Review | Technical and manufacturing readiness assessment |
| `manufacturing_bom.xlsx` | BOM | Final BOM with approved suppliers |
| `production_timeline.xlsx` | Planning | Manufacturing schedule |

Decision: **Approved for production. → Pv1**

---

## After Pv1: what validation caught that verification couldn't

`6_VALIDATION.xlsx` holds `VAL-SYS-03`, which traces straight back to `PRD-SYS-03`, never to an SRS. Validation asks a different question than verification does: not "did we build it right," but "did we build the right thing."

A three-unit field beta reported results on 2026-04-02. Two units reached day 30. **The third died on day 19.** It was mounted on a wall that gets the afternoon sun. The case had been running well above room temperature for hours every day, and at that temperature the battery was never going to hold a 30-day charge.

Nothing was built wrong. Every bench test passed, honestly. `PRD-SYS-03` simply never had a temperature range in it, so the architecture never modeled heat, no risk was written for it, and nothing downstream had any reason to catch it.

There is no rule engine behind what happens next, and no banner. `VAL-SYS-03` is recorded FAIL, which makes it 🔴 red, and Mini-PLM recomputes status from the graph on every read: a node is red if any test reachable downstream of it has failed. `PRD-SYS-03` is the only item above `VAL-SYS-03`, so the failure taints it and the requirement turns red.

What *stays* green is the point. `VER-ELE-09` → `SRS-ELE-01` → `IFACE-ELE-02` / `BLOCK-ELE-02` sit in the other branch under `PRD-SYS-03` and never reach the failing validation, so they keep passing, honestly. A red requirement sitting on top of a fully green verification chain is exactly what a correctly built wrong requirement looks like in the matrix.

The fix isn't a firmware patch. `PRD-SYS-03` gets rewritten with an operating range, and the architecture and specs get re-derived against it in **I8**. Iteration numbering never resets, even after Pv1.

**Exit criterion (I8):** `VER-SYS-11` — 30-day battery life re-verified at the top of the newly specified operating temperature range, not at room temperature. I8 has no section of its own above because it opened after Pv1, but it declares an exit criterion like any other iteration.

This is the case worth keeping in mind: a correctly built wrong requirement is invisible to any process that only verifies. Verification never questions the requirement it's checking against. Validation is what closes that loop.

> **This is the consumer-product version.** InkFrame is a non-regulated e-reader — validation surfacing a gap after Pv1 costs a field fix, not a recall. For a medical device or another safety-critical product, this same validation work has to happen *before* S3 approves Pv1, not after. The lesson about a correctly built wrong requirement still holds; only the point in the sequence where you're allowed to find out about it moves. See [The IIL methodology](The-IIL-Methodology#pv-production-version) for the general rule.

---

## What this looks like in Mini-PLM

At the end of this project, the workspace shows:

InkFrame Reader
├── 💿 I1  (3 files)
├── 💿 I2  (4 files)
├── 💿 I3  (4 files)
├── ⛩ S1  (3 files — approved)
├── 💿 I4  (4 files)
├── 💿 I5  (3 files)
├── ⛩ S2  (approved)
├── 💿 I6  (3 files)
├── 💿 I7  (5 files)
├── ⛩ S3  (3 files — production approved)
├── Pv1
└── 💿 I8  (in progress — PRD-SYS-03 revision, opened after field validation failure)
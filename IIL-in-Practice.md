# IIL in practice

This page walks through a concrete example of the Integrated Innovation Lifecycle applied to a real product, showing what files get created, what decisions get made, and how Mini-PLM organizes it all.

---

## Example: Solar-powered mill controller

A solar-powered grain mill controller that runs without batteries, powered directly by a solar panel. It monitors voltage and current in real time, adjusts motor speed based on available power, and has a simple operator UI.

This product spans firmware, electronics, and mechanical design. Exactly the kind of cross-domain project IIL was built for.

It ran as three phases, closed by three stage gates:

```
Proof of concept        I1 → I2 → I3           → ⛩ S1
Prototype 2             I4 → I5                → ⛩ S2
Pilot / production      I6 → I7 → I8 → I9      → ⛩ S3   → Pv1
```

A phase name is a label on a stage's worth of iterations, not on a single iteration — and the number of iterations inside a phase is not fixed. A well-understood phase might close in one iteration; a phase full of surprises might take five. The methodology doesn't prescribe a cadence, only the checkpoint. Here it went three, then two, then four, and the reasons are in the notes below each gate.

Individual iterations get short engineering labels — what was built or tested — rather than business-phase names. The phase is the thing above them.

---

## Phase 1 — Proof of concept (I1–I3, closed by S1)

### 💿 I1 — Breadboard solar-to-motor test

Can we run a motor directly from solar power and control it?

| File | Type | Purpose |
|---|---|---|
| `poc_solar_motor.ino` | Firmware | Basic Arduino sketch testing direct solar-to-motor |
| `solar_panel_test_data.csv` | Data | Voltage/current measurements across light conditions |
| `concept_notes.md` | Docs | Design rationale, constraints, open questions |

Outcome: Direct solar operation is viable. Power fluctuations need active management.

---

### 💿 I2 — STM32 platform with current sensing

Move to a proper microcontroller, add current sensing.

| File | Type | Purpose |
|---|---|---|
| `controller_v2.cpp` | Firmware | STM32F303 with PWM motor control |
| `sensor_board_v1.kicad_sch` | Schematic | First PCB with INA219 current/voltage sensor |
| `enclosure_concept.step` | Mechanical | Initial enclosure, rough dimensions |
| `prototype_test_report.pdf` | Test report | Integration results, sensor accuracy |

Outcome: Sensor accuracy is improved. Motor stalls during cloud cover transitions; control algorithm needs work.

---

### 💿 I3 — Stall fix and operator UI

Fix the stall issue, add operator UI, get it demo-ready.

| File | Type | Purpose |
|---|---|---|
| `controller_v3.cpp` | Firmware | Revised algorithm with soft-start and cloud handling |
| `sensor_board_v2.kicad_sch` | Schematic | Updated PCB with better power filtering |
| `enclosure_v2.step` | Mechanical | Refined enclosure with ventilation |
| `ui_mockup.pdf` | Design | Operator display layout |
| `dv3_test_results.csv` | Data | Full-day solar operation metrics |
| `user_feedback_notes.md` | Docs | Field operator feedback |

Outcome: Runs a full day without stalling. Operator wants larger display text and a manual override switch.

---

### ⛩ S1 — Stage gate review

Should we invest in optimizing this for production?

| File | Type | Purpose |
|---|---|---|
| `s1_revision_report.pdf` | Review | Consolidated findings from I1–I3 |
| `s1_risk_assessment.pdf` | Review | Risks: solar panel sizing, display cost, enclosure sealing |
| `product_roadmap_v1.xlsx` | Planning | Timeline and resource plan for the next phase |
| `cost_estimate_v1.xlsx` | Financial | BOM cost estimate at current design point |

Decision: **Go.** Core concept validated. Move to optimization with focus on cost reduction and weather sealing.

*Three iterations to close this phase. The stall discovered in I2 needed a full iteration of its own to fix and re-test — that was I3, still inside the proof-of-concept phase, not a new one.*

---

## Phase 2 — Prototype 2 (I4–I5, closed by S2)

### 💿 I4 — Custom PCB and cost reduction

Custom PCB, better BOM, improved power management.

| File | Type | Purpose |
|---|---|---|
| `controller_v4.cpp` | Firmware | Optimized power management with MPPT-like tracking |
| `main_board_v1.kicad_sch` | Schematic | Custom PCB replacing dev board + breakout approach |
| `main_board_v1.kicad_pcb` | PCB layout | Board layout ready for fab |
| `enclosure_v3.step` | Mechanical | Production-intent enclosure with IP54 sealing |
| `enclosure_v3.dxf` | Manufacturing | Flat pattern for sheet metal fab |
| `bom_v1.xlsx` | BOM | Full bill of materials with sourcing and pricing |

Outcome: Unit cost down 35% from moving off dev boards. Power efficiency up 20%.

---

### 💿 I5 — Display housing and firmware hardening

Operator UI improvements, firmware hardening.

| File | Type | Purpose |
|---|---|---|
| `controller_v5.cpp` | Firmware | Production-grade with watchdog and error recovery |
| `display_module.step` | Mechanical | Larger display housing per operator feedback |
| `ux_test_report.pdf` | Test report | Usability testing with 3 operators |
| `integration_test_log.csv` | Data | 72-hour continuous operation data |

Outcome: All operators completed tasks without help. Zero crashes in 72 hours.

---

### ⛩ S2 — Stage gate review

Ready for final production work?

| File | Type | Purpose |
|---|---|---|
| `s2_revision_report.pdf` | Review | Performance data, cost analysis, feedback summary |
| `s2_cost_analysis.xlsx` | Financial | Per-unit cost at 100, 500, and 1000 unit runs |
| `compliance_checklist.pdf` | Regulatory | CE/FCC pre-assessment |
| `updated_roadmap.xlsx` | Planning | Final phase timeline |

Decision: **Go.** Design meets performance and cost targets.

*Two iterations this time. The custom board worked on the first spin and the cost target came in on I4, so the phase closed early. A respin would have added an iteration or two — same phase, same gate, just longer.*

---

## Phase 3 — Pilot and production readiness (I6–I9, closed by S3)

### 💿 I6 — Stress and environmental testing

| File | Type | Purpose |
|---|---|---|
| `controller_v6.cpp` | Firmware | Final firmware with OTA update capability |
| `stress_test_report.pdf` | Test report | Temperature cycling, voltage spike/drop tests |
| `thermal_cycling_data.csv` | Data | Chamber run, −10 °C to 60 °C |

Outcome: Enclosure seal fails above 55 °C. Gasket material and board mounting both need changes.

---

### 💿 I7 — Production-final board and DFM

| File | Type | Purpose |
|---|---|---|
| `main_board_v2.kicad_sch` | Schematic | Production-final board with test points |
| `main_board_v2.kicad_pcb` | PCB layout | Panelised layout, fiducials, DFM changes applied |
| `dfm_review_notes.md` | Docs | Assembler feedback and the changes made from it |

Outcome: Assembler flags two 0402 parts as hand-place risks; both swapped to 0603.

---

### 💿 I8 — Pilot build on production tooling

| File | Type | Purpose |
|---|---|---|
| `pilot_build_report.pdf` | Test report | 25-unit pilot run on production tooling |
| `first_article_inspection.xlsx` | Quality | Dimensional and electrical FAI results |
| `assembly_manual.pdf` | Docs | Step-by-step assembly instructions |
| `enclosure_production.step` | Mechanical | Final production CAD with tolerances |
| `enclosure_production.dxf` | Manufacturing | Production flat pattern |

Outcome: 23 of 25 pass first time. Two failures traced to a connector seating step missing from the manual.

---

### 💿 I9 — Release candidate

| File | Type | Purpose |
|---|---|---|
| `controller_release.cpp` | Firmware | Release candidate, version locked |
| `main_board_production.kicad_pcb` | PCB layout | Production Gerber-ready layout |
| `qc_checklist.pdf` | Quality | QC checklist for manufacturing |
| `compliance_test_report.pdf` | Regulatory | CE/FCC test-house results |

Outcome: Compliance passed. Assembly manual updated with the connector step from I8.

---

### ⛩ S3 — Final stage gate review

| File | Type | Purpose |
|---|---|---|
| `s3_final_review.pdf` | Review | Technical, financial, and market assessment |
| `manufacturing_bom.xlsx` | BOM | Final BOM with approved suppliers and lead times |
| `production_timeline.xlsx` | Planning | Manufacturing schedule and logistics |
| `certification_status.pdf` | Regulatory | CE/FCC status and pending items |

Decision: **Approved for production. → Pv1**

*Four iterations here, twice what the previous phase needed. The thermal failure in I6 and the pilot-build findings in I8 were the kind of thing no amount of prototyping predicts — which is exactly why the phase length isn't decided up front.*

---

## What this looks like in Mini-PLM

At the end of this project, the workspace shows:

```
Solar Mill Controller
├── 💿 I1  (3 files)   ┐
├── 💿 I2  (4 files)   ├ Proof of concept
├── 💿 I3  (6 files)   ┘
├── ⛩ S1  (4 files — approved)
├── 💿 I4  (6 files)   ┐ Prototype 2
├── 💿 I5  (4 files)   ┘
├── ⛩ S2  (4 files — approved)
├── 💿 I6  (3 files)   ┐
├── 💿 I7  (3 files)   ├ Pilot / production readiness
├── 💿 I8  (5 files)   │
├── 💿 I9  (4 files)   ┘
└── ⛩ S3  (4 files — production approved)
```

Mini-PLM stores the iterations and the gates. The phase brackets on the right are the reading, not a separate object in the tool — a phase is simply the run of iterations between two gates, and you name it in the stage's own review documents.

Every file is versioned. Every decision is documented. Every stage gate has a paper trail. If someone asks "why did you pick the INA219 over the INA226?" the answer is in the I2 test report, linked to the revision that made the switch.

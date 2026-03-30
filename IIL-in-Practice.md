# IIL in practice

This page walks through a concrete example of the Integrated Innovation Lifecycle applied to a real product, showing what files get created, what decisions get made, and how Mini-PLM organizes it all.

---

## Example: Solar-powered mill controller

A solar-powered grain mill controller that runs without batteries, powered directly by a solar panel. It monitors voltage and current in real time, adjusts motor speed based on available power, and has a simple operator UI.

This product spans firmware, electronics, and mechanical design. Exactly the kind of cross-domain project IIL was built for.

---

## Stage 1: Concept and early prototyping

### 💿 I1 — Proof of concept

Can we run a motor directly from solar power and control it?

Files uploaded to I1:

| File | Type | Purpose |
|---|---|---|
| `poc_solar_motor.ino` | Firmware | Basic Arduino sketch testing direct solar-to-motor |
| `solar_panel_test_data.csv` | Data | Voltage/current measurements across light conditions |
| `concept_notes.md` | Docs | Design rationale, constraints, open questions |

Outcome: Direct solar operation is viable. Power fluctuations need active management.

---

### 💿 I2 — Initial prototype

Move to a proper microcontroller, add current sensing.

Files uploaded to I2:

| File | Type | Purpose |
|---|---|---|
| `controller_v2.cpp` | Firmware | STM32F303 with PWM motor control |
| `sensor_board_v1.kicad_sch` | Schematic | First PCB with INA219 current/voltage sensor |
| `enclosure_concept.step` | Mechanical | Initial enclosure, rough dimensions |
| `prototype_test_report.pdf` | Test report | Integration results, sensor accuracy |

Outcome: Sensor accuracy is improved. Motor stalls during cloud cover transitions; control algorithm needs work.

---

### 💿 I3 — Prototype refinement

Fix the stall issue, add operator UI, get it demo-ready.

Files uploaded to I3:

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

Files uploaded to S1:

| File | Type | Purpose |
|---|---|---|
| `s1_revision_report.pdf` | Review | Consolidated findings from I1-I3 |
| `s1_risk_assessment.pdf` | Review | Risks: solar panel sizing, display cost, enclosure sealing |
| `product_roadmap_v1.xlsx` | Planning | Timeline and resource plan for Stage 2 |
| `cost_estimate_v1.xlsx` | Financial | BOM cost estimate at current design point |

Decision: **Go.** Core concept validated. Move to optimization with focus on cost reduction and weather sealing.

---

## Stage 2: Optimization and pre-production

### 💿 I4 — Advanced prototype

Custom PCB, better BOM, improved power management.

Files uploaded to I4:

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

### 💿 I5 — Feature optimization

Operator UI improvements, firmware hardening.

Files uploaded to I5:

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

Files uploaded to S2:

| File | Type | Purpose |
|---|---|---|
| `s2_revision_report.pdf` | Review | Performance data, cost analysis, feedback summary |
| `s2_cost_analysis.xlsx` | Financial | Per-unit cost at 100, 500, and 1000 unit runs |
| `compliance_checklist.pdf` | Regulatory | CE/FCC pre-assessment |
| `updated_roadmap.xlsx` | Planning | Final stage timeline |

Decision: **Go.** Design meets performance and cost targets.

---

## Stage 3: Final optimization and production readiness

### 💿 I6 — Final optimization

Files uploaded to I6:

| File | Type | Purpose |
|---|---|---|
| `controller_v6.cpp` | Firmware | Final firmware with OTA update capability |
| `main_board_v2.kicad_sch` | Schematic | Production-final board with test points |
| `stress_test_report.pdf` | Test report | Temperature cycling, voltage spike/drop tests |

---

### 💿 I7 — Release candidate

Files uploaded to I7:

| File | Type | Purpose |
|---|---|---|
| `controller_release.cpp` | Firmware | Release candidate, version locked |
| `main_board_production.kicad_pcb` | PCB layout | Production Gerber-ready layout |
| `enclosure_production.step` | Mechanical | Final production CAD with tolerances |
| `enclosure_production.dxf` | Manufacturing | Production flat pattern |
| `assembly_manual.pdf` | Docs | Step-by-step assembly instructions |
| `qc_checklist.pdf` | Quality | QC checklist for manufacturing |

---

### ⛩ S3 — Final stage gate review

Files uploaded to S3:

| File | Type | Purpose |
|---|---|---|
| `s3_final_review.pdf` | Review | Technical, financial, and market assessment |
| `manufacturing_bom.xlsx` | BOM | Final BOM with approved suppliers and lead times |
| `production_timeline.xlsx` | Planning | Manufacturing schedule and logistics |
| `certification_status.pdf` | Regulatory | CE/FCC status and pending items |

Decision: **Approved for production. → Pv1**

---

## What this looks like in Mini-PLM

At the end of this project, the workspace shows:

```
Solar Mill Controller
├── 💿 I1  (3 files)
├── 💿 I2  (4 files)
├── 💿 I3  (6 files)
├── ⛩ S1  (4 files — approved)
├── 💿 I4  (6 files)
├── 💿 I5  (4 files)
├── ⛩ S2  (4 files — approved)
├── 💿 I6  (3 files)
├── 💿 I7  (6 files)
└── ⛩ S3  (4 files — production approved)
```

Every file is versioned. Every decision is documented. Every stage gate has a paper trail. If someone asks "why did you pick the INA219 over the INA226?" the answer is in the I2 test report, linked to the revision that made the switch.

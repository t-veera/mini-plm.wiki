# The IIL methodology

The **Integrated Innovation Lifecycle (IIL)** is a product development methodology that pairs agile iteration speed with stage-gate discipline. It came out of 11 years of shipping hardware products across embedded systems, electronics, and mechanical design.

Mini-PLM is built around IIL. Every product you create follows this structure, whether you're building a PCB, a mechanical enclosure, a firmware system, or all three at once.

---

## The problem IIL solves

Hardware product development sits in an awkward gap between two worlds.

**Pure agile** (sprints, standups, continuous deployment) works for software but falls apart when you're waiting on PCB fab houses, machining lead times, and physical test fixtures. You can't "deploy to production" a circuit board.

**Pure stage-gate** (waterfall-style phase reviews) gives you structure but moves too slowly for early exploration. You don't need a formal review meeting before you've even proven the concept on a breadboard.

IIL bridges this. Fast iterations for the work. Formal gates for the decisions.

---

## Structure

```
💿 I1 → 💿 I2 → 💿 I3 → ⛩ S1 → 💿 I4 → 💿 I5 → ⛩ S2 → 💿 I6 → 💿 I7 → ⛩ S3 → Pv1
```

### 💿 Disc iterations (I)

Each disc iteration is a build-test-learn cycle. You design something, build or prototype it, test it, document what you learned, and move on. They're meant to be fast and focused.

What typically goes into an iteration: CAD files (STEP, STL, DXF), PCB designs (KiCad schematics, Gerber files), firmware and code (.ino, .cpp, .py), test reports and data (PDF, CSV, Excel), documentation and notes (Markdown, Word).

Iterations are numbered across the entire product lifecycle (I1 through I7+), not reset within each stage.

### ⛩ Torii gate stages (S)

A stage gate is a formal decision checkpoint. You stop, consolidate what you've learned across the preceding iterations, and decide: advance, rework, or pivot.

What typically goes into a stage: revision reports, aggregated test data, risk assessments, updated cost analyses, go/no-go decision documentation.

### Pv (production version)

Once the final stage gate passes, the product is approved for production. First production release is Pv1. Later production revisions are Pv2, Pv3, etc.

---

## The three stages

A typical IIL product passes through three stages. The framework is flexible enough to add more if the product needs it.

### Stage 1: Concept and early prototyping

**Goal:** Prove the core concept works.

| Iteration | Focus |
|---|---|
| I1 | Basic proof-of-concept. Minimal hardware, minimal code. Does this idea work at all? |
| I2 | Upgrade the platform. Integrate the essential sensors or components. Refine what I1 revealed. |
| I3 | Demonstrable prototype. Basic UI, improved firmware, initial user tests. |

**⛩ S1 review:** Aggregate data from I1-I3. Evaluate feasibility, early user feedback, and risk. Decide whether to advance to optimization or loop back.

### Stage 2: Optimization and pre-production

**Goal:** Optimize the design for production readiness and cost targets.

| Iteration | Focus |
|---|---|
| I4 | Advanced hardware. Optimize sensor performance. Update BOM to reflect cost targets. |
| I5 | UI/UX refinement. Firmware hardening. Tighter cross-domain integration (hardware, software, mechanical). |

**⛩ S2 review:** Evaluate performance metrics, cost analysis, integration quality. Ready for final production work, or does something need rework?

### Stage 3: Final optimization and production readiness

**Goal:** Lock down the design and prepare for manufacturing.

| Iteration | Focus |
|---|---|
| I6 | Final tweaks. Stress testing. Resolve remaining issues. |
| I7 | Production-ready prototype. Release candidate. Compliance checks. Full documentation. |

**⛩ S3 review:** Final evaluation of technical performance, unit cost, manufacturability, and market readiness. Formal approval for production (Pv1).

---

## How this maps to Mini-PLM

| IIL concept | Mini-PLM element | How to create it |
|---|---|---|
| Product | Product | + button next to the product selector |
| Disc iteration (I) | Iteration (I1, I2, ...) | 💿 icon in the toolbar |
| Torii gate stage (S) | Stage (S1, S2, ...) | ⛩ icon in the toolbar |
| Files and artifacts | Uploaded files | Upload icon, or right-click a parent file |
| Revisions | Automatic versioning | Upload the same filename again |
| Status tracking | In-Work / Review / Released | Status dropdown on each file |

You don't have to follow the exact I1-I7, S1-S3 pattern. A simple project might use I1, I2, S1, I3, S2, Pv1. A complex one might need ten iterations and four stage gates. The structure adapts to the product.

---

## IIL vs other approaches

| | IIL | Pure agile | Traditional stage-gate |
|---|---|---|---|
| Iteration speed | Fast (within stages) | Fast | Slow |
| Formal decision points | Yes (torii gates) | No (continuous) | Yes (heavy) |
| Hardware-friendly | Built for it | Struggles with lead times | Works but slow |
| Cross-domain | Software + electronics + mechanical | Primarily software | Domain-agnostic but rigid |
| File/artifact management | Part of the methodology | Not addressed | Usually a separate system |

→ [See IIL in practice with a worked example](IIL-in-Practice)

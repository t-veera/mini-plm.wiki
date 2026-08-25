# The IIL methodology

The **Iterative Integration Loop (IIL)** is a product development methodology that pairs agile iteration speed with stage-gate discipline. It came out of 11 years of shipping hardware products across embedded systems, electronics, and mechanical design.

Mini-PLM is built around IIL. Every product you create follows this structure, whether you're building a PCB, a mechanical enclosure, a firmware system, or all three at once.

---

## The problem IIL solves

Hardware product development sits in an awkward gap between two worlds.

**Pure agile** (sprints, standups, continuous deployment) works for software but falls apart when you're waiting on PCB fab houses, machining lead times, and physical test fixtures. You can't "deploy to production" a circuit board.

**Pure stage-gate** (waterfall-style phase reviews) gives you structure but moves too slowly for early exploration. You don't need a formal review meeting before you've even proven the concept on a breadboard.

IIL bridges this. Fast iterations for the work. Formal gates for the decisions.

---

## Who IIL is for

**For:** hardware NPD teams of 3 to 10 people, working cross-domain (firmware, electronics, mechanical, or some mix), past a working breadboard prototype, without a PMO or an enterprise PLM system, and light on budget.

**Not for:**

- **Solo builders and two-person hobby projects.** Use the tool — file management, versioning, the BOM — and skip the gates. A gate needs someone other than you to say no, and a team of one or two doesn't have that person to spare.
- **Enterprise teams with existing process staff.** If you already have a PMO, a Stage-Gate practice, and dedicated reviewers, you don't need IIL's discipline bolted onto a lighter process — you need the enterprise Agile-Stage-Gate hybrids this methodology sits below (see [Position against prior art](#position-against-prior-art)).

### When to graduate out of IIL

IIL is deliberately the first methodology a team uses, not the last. Two things typically trigger the move: the team grows past ten people, or it takes on institutional investment with its own process requirements.

At that point, move toward **Agile-Stage-Gate hybrids** (Cooper & Sommer) for the general product line, or the **V-Model** if you're now formally regulated and need a documented verification-and-validation structure an auditor or notified body will recognize by name.

What transfers: the six-document traceability habit, the gate-record discipline, and — for regulated products — a validation-before-release habit most teams don't build until an audit forces them to. None of it gets thrown away; it's the same discipline wearing a heavier process once you can afford to run one.

---

## Structure

```
💿 I1 → 💿 I2 → 💿 I3 → ⛩ S1 → 💿 I4 → 💿 I5 → ⛩ S2 → 💿 I6 → 💿 I7 → ⛩ S3 → Pv1
```

A phase name is a label on a stage's worth of iterations, not on a single iteration — and the number of iterations inside a phase is not fixed. A well-understood phase might close in one iteration; a phase full of surprises might take five. The methodology doesn't prescribe a cadence, only the checkpoint. Read the sequence above as one product's shape, not as a template to copy.

### 💿 Disc iterations (I)

Each disc iteration is a build-test-learn cycle. You design something, build or prototype it, test it, document what you learned, and move on. They're meant to be fast and focused.

What typically goes into an iteration: CAD files (STEP, STL, DXF), PCB designs (KiCad schematics, Gerber files), firmware and code (.ino, .cpp, .py), test reports and data (PDF, CSV, Excel), documentation and notes (Markdown, Word).

Iterations are numbered continuously across the entire product lifecycle — I1, I2, I3 and onward — not reset within each stage or phase. The numbering says nothing about which phase an iteration belongs to; the stage gate between them does.

**Exit criterion.** Before an iteration opens, it declares what has to be true for it to close: a specific verification test ID — reusing the existing traceability machinery, not a new document type and not a free-text field. When that test passes, the iteration closes.

**A failed exit criterion escalates, it doesn't repeat.** If the exit-criterion test fails, the iteration does not silently continue and does not repeat itself by default. It escalates straight to a stage gate, where the decision is the normal one: advance, rework, or pivot.

This is what stops an iteration running forever. IIL deliberately doesn't fix iteration length, so it needs something other than a clock to catch open-ended drift. A named exit criterion, and an automatic escalation the moment it fails, is that mechanism.

One stated exception: I1 has no prior verification test to declare against, since nothing has been built yet. I1 closes on its proof-of-concept outcome; the exit-criterion discipline starts at I2.

**Not every stream runs in every iteration.** An iteration is a slice of time, not a checklist of domains. A mechanical stream can have nothing to do in an iteration that is entirely about signal processing, and that is a correctly scoped iteration — not a planning error and not a sign the iteration was badly cut.

- A dormant stream is normal. It doesn't need justifying at the gate.
- Streams carry different amounts of work in the same iteration. Expected, not a balance problem to fix.
- What matters is that the streams which *are* active run in parallel. Not that all of them are always active.

The failure mode this exists to prevent is inventing filler work so every stream looks busy. On a small budget filler work costs real money, it produces files nobody needed, and it makes the iteration take longer to close than the actual work required.

### ⛩ Torii gate stages (S)

A stage gate is a formal decision checkpoint. You stop, consolidate what you've learned across the preceding iterations, and decide: advance, rework, or pivot.

What typically goes into a stage: revision reports, aggregated test data, risk assessments, updated cost analyses, go/no-go decision documentation.

**What a gate produces.** A gate is not just the point where a decision happens to become visible — it produces its own record, kept as light as everything else in IIL:

- **Named participants**, including at least one person independent of the work being reviewed and familiar enough with it to hold an informed opinion. On a team this size, that person is normally external: an academic advisor, a clinical collaborator, a supplier you work with regularly, a mentor. Naming this role explicitly is deliberate, not accidental — a team this small has no internal candidate.
- **A written record** of what was reviewed, who attended, the decision, and any actions raised. One document, not a process.
- **An explicit decision** — advance, rework, or pivot — recorded in that document, not implied by whatever happens next.
- **The exit-criterion validity answer**, when a failure is what opened the gate — and the requirement defect it raised, if the criterion turned out to be wrong.
- For regulated products, this record **is** the design review record (ISO 13485 §7.3.5). It doesn't need a second, separate artifact.

This stays one artifact per gate. IIL is for teams with no process staff.

**Choosing that person.** Independence is necessary and not sufficient. Someone who follows the project monthly and someone who meets it for the first time at the gate are not the same reviewer, even if both are equally independent.

An approver with no standing context does one of two things: signs whatever is put in front of them, or blocks on something they've misunderstood. Both produce a document with a signature and no judgment behind it — the letter of a design review and none of its purpose. The second is worse than the first, because it also costs you a month.

So treat continuity as a selection criterion alongside independence. You want someone with periodic exposure to the work: a standing monthly call, an advisor who reads the updates, a supplier you've been talking to through the build. Not a name brought in cold on the day because they had the right title. If the only available reviewer is cold, brief them *before* the gate rather than at it — an hour beforehand buys more than the meeting itself.

**Was the exit criterion valid?** When a gate opens because an exit criterion failed, it answers one question before it decides anything else, and writes the answer down:

> *Is the exit criterion still valid?*

A FAIL has two causes that look identical from outside:

- **The device didn't meet the criterion.** An engineering problem. Rework, or pivot.
- **The criterion was wrong** — unsourced, physically unachievable, or measuring the wrong quantity. Nothing is wrong with the device.

The second masquerades as the first, and it is expensive. A team can fail three times against an impossible number and conclude the design is broken, when the number was never reachable and no amount of rework would have got there. Asking the question out loud is what separates the two.

If the criterion was wrong, correcting it is a **requirement defect**. Log it as one. It is not a pivot — calling it a pivot buries a documentation problem inside a product decision, and the next person reading the gate record will think the product changed direction when all that happened was a bad number got fixed. The iteration then re-runs against the corrected criterion. This is the one case where an iteration repeats, and it repeats by recorded decision rather than by drift.

The test outcome stays binary: `PASS` / `FAIL` / `NOT RUN`. There is no fourth value. "The criterion was wrong" is an answer to a gate question, not a test result — the test really did fail, against a number that shouldn't have been there.

**Worth watching:** a team that keeps finding invalid criteria doesn't have an engineering problem, it has a requirements problem. Two or three requirement defects across consecutive gates means criteria are being written without a source — guesses with decimal points on them. That's fixable, but not by building anything.

### Pv (production version)

Once the final stage gate passes, the product is approved for production. First production release is Pv1. Later production revisions are Pv2, Pv3, etc.

**Regulated and safety-critical products.** The sequence above assumes validation can safely happen after Pv1 — true for a consumer product where a field failure costs a support ticket. For a medical device, or anything else where a field failure is a recall, it doesn't hold. Validation activities move before the final stage gate, and that gate cannot approve Pv1 until validation evidence exists against every must-have requirement. What doesn't change is the underlying lesson: a correctly built wrong requirement is invisible to verification alone, and only validation catches it. What changes is where in the sequence you find out — before the gate that would have shipped it, instead of after.

See [IIL in practice](IIL-in-Practice#after-pv1-what-validation-caught-that-verification-couldnt) for the consumer-product version of this story, where validation after Pv1 is exactly what should happen.

### A note on notation

The 💿 and ⛩ icons are presentation only — in Mini-PLM's UI they're rendered icons (a disc and a torii-gate glyph), not literal Unicode characters, and this wiki uses the emoji as a stand-in for them in running text.

The canonical, ASCII-safe form is the plain label: `I1`, `S1`, `Pv1`. Use that form — not the emoji — in filenames, exported reports, a design history file, or a grant annexure, anywhere the document might be printed, emailed, or opened in a tool that doesn't render emoji cleanly. Every ID and filename convention elsewhere on this wiki (`PRD-SYS-03`, `1_PRD.md`, `s1_revision_report.pdf`) already follows this — the icons never appear inside an ID or a filename, only as heading decoration.

---

## Phases and stage gates

A **phase** is a named span of development — proof of concept, prototype, pilot — and it ends at a stage gate. It is not another word for an iteration. The phase name belongs to the whole run of iterations leading up to the gate, however many that turns out to be.

Iterations themselves get short engineering labels: what was built or tested, not what business phase it belonged to. "I4 — custom PCB and cost reduction" is a useful label. "I4 — advanced prototype" is a phase name wearing an iteration's clothes, and it invites the assumption that every phase is one iteration long.

The example below is one product's shape. The iteration counts differ per phase on purpose — three, then two, then four — because that is what actually happens.

### Phase 1 — Proof of concept → ⛩ S1

**Goal:** Prove the core concept works.

| Iteration | What got built |
|---|---|
| I1 | Breadboard rig, minimal firmware. Does this idea work at all? |
| I2 | Move to a real microcontroller platform, integrate the essential sensors |
| I3 | Demo-able unit: basic UI, improved firmware, first user tests |

**⛩ S1 review:** Aggregate data from I1–I3. Evaluate feasibility, early user feedback, and risk. Advance, rework, or pivot.

### Phase 2 — Prototype 2 → ⛩ S2

**Goal:** Optimize the design for production readiness and cost targets.

| Iteration | What got built |
|---|---|
| I4 | Custom PCB replacing dev boards, BOM driven to the cost target |
| I5 | UI/UX refinement, firmware hardening, tighter cross-domain integration |

**⛩ S2 review:** Evaluate performance metrics, cost analysis, integration quality. Ready for production work, or does something need rework?

This phase closed in two iterations because the cost work landed on the first attempt. Had the board needed a respin, it would have taken three or four, and that would have been the same phase — not a new one.

### Phase 3 — Pilot and production readiness → ⛩ S3

**Goal:** Lock down the design and prepare for manufacturing.

| Iteration | What got built |
|---|---|
| I6 | Stress and environmental testing, remaining issues resolved |
| I7 | Production-final board with test points, DFM changes |
| I8 | Pilot build on production tooling, assembly documentation |
| I9 | Release candidate: version-locked firmware, compliance checks, full docs |

**⛩ S3 review:** Final evaluation of technical performance, unit cost, manufacturability, and market readiness. Formal approval for production (Pv1).

Four iterations here, against two in the previous phase. Pilot builds surface tooling and assembly problems that no amount of prototyping predicts, so this phase runs long more often than not.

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

You don't have to follow the exact I1–I9, S1–S3 pattern above. A simple project might use I1, I2, S1, I3, S2, Pv1. A complex one might need ten iterations and four stage gates. The structure adapts to the product — the phase names and the gate positions are yours to set.

---

## IIL vs other approaches

| | IIL | Pure agile | Traditional stage-gate |
|---|---|---|---|
| Iteration speed | Fast (within stages) | Fast | Slow |
| Formal decision points | Yes (torii gates) | No (continuous) | Yes (heavy) |
| Hardware-friendly | Built for it | Struggles with lead times | Works but slow |
| Cross-domain | Software + electronics + mechanical | Primarily software | Domain-agnostic but rigid |
| File/artifact management | Part of the methodology | Not addressed | Usually a separate system |

---

## Position against prior art

Fast iterations paired with formal gates is not a new idea. Cooper and Sommer's Agile-Stage-Gate hybrid work (*Journal of Product Innovation Management*, 2016; *Research-Technology Management*, 2016) describes exactly this pattern, and it's the dominant published model for combining agile execution with stage-gate governance. AAMI TIR45 documents the same pairing specifically for agile in medical device software. Boehm's Spiral model made the case for risk-driven iterative cycles decades before either.

IIL doesn't claim the fast-iterations-plus-formal-gates idea. What it claims is narrower: Cooper and Sommer's hybrids describe what large manufacturers do, and that description assumes a PMO to run the gates and a PLM system to hold the record. IIL is an executable implementation of the same principle for teams that have neither — three to ten people, no process staff, no enterprise PLM budget — with artifact traceability built into the method itself rather than bolted on as a separate compliance exercise afterward.

---

→ [See IIL in practice with a worked example](IIL-in-Practice)

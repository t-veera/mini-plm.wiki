# Mini-PLM

**Self-hosted product lifecycle management for teams that build hardware.**

Mini-PLM is a PLM tool built on the [Iterative Integration Loop (IIL)](#the-methodology), a methodology developed over 11 years of shipping hardware products across software, electronics, and mechanical domains. It gives small and mid-size teams a single place to organize files, track revisions, and manage costs as products move from concept to production. No SaaS subscriptions. No vendor lock-in. Your server, your data.

> **Mini-PLM is for hardware teams who need structured product development but can't justify enterprise PLM.**

<!-- TODO: Add screenshot of the main workspace here -->
<!-- ![Mini-PLM Workspace](images/workspace-overview.png) -->

---

## Why this exists

Most PLM tools assume you have 50+ engineers and a dedicated IT department. They cost tens of thousands per seat and take months to deploy.

Meanwhile, small teams shipping real products end up with a mess of Google Drive folders, Slack threads, and spreadsheets. Files get lost. Decision context evaporates. Nobody knows which revision of the enclosure matches which firmware build.

Mini-PLM fixes this:

- **One place for every file type.** STL, STEP, DXF, KiCad, PDF, code, spreadsheets, markdown. All previewable in-browser.
- **Automatic revision control.** Upload the same filename again and it becomes version 2. Every revision is tracked with change descriptions.
- **A methodology built in.** Products are organized into 💿 disc iterations (rapid prototyping cycles) and ⛩ torii gate stages (formal review checkpoints), following the IIL framework.
- **A traceability matrix.** Upload PRD, architecture, risk, spec, verification, and validation docs. Mini-PLM builds a live lineage graph and marks each item green, yellow, or red based on whether it traces through to a passing test.
- **A dynamic BOM.** Cost rolls up automatically from hardware files and uploaded BOM spreadsheets, split into Electronics, Mechanical, and Misc, and exports to CSV.
- **Self-hosted.** Runs on Docker. Deploy it on a NAS, a VPS, or a spare laptop.
- **Your files stay yours.** Every upload is written to a real folder on your own server, in the structure you built, under the names you gave it. Uninstalling Mini-PLM does not touch a single one of them: the tool is disposable, your work was never inside it.

---

## The methodology

Mini-PLM isn't just a file manager with version control. It's built around the **Iterative Integration Loop (IIL)**, a hybrid methodology that pairs agile iteration speed with stage-gate discipline.

```
💿 I1 → 💿 I2 → 💿 I3 → ⛩ S1 → 💿 I4 → 💿 I5 → ⛩ S2 → 💿 I6 → 💿 I7 → ⛩ S3 → Pv1
```

- **💿 Disc iterations (I1, I2, ...)** are rapid build-test-learn cycles. Upload your CAD, firmware, test reports, and design docs. Iterate fast.
- **⛩ Torii gate stages (S1, S2, S3)** are formal checkpoints. Consolidate what you've learned, review readiness, decide: go, rework, or pivot.
- **Pv1** is your production release.

→ [Read the full IIL methodology](The-IIL-Methodology)

---

## Quick start

Install [Docker Desktop](https://docs.docker.com/get-docker/), then run the one-liner for your platform:

**Linux:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/linux/install.sh | bash
```

**macOS:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/mac/install.sh | bash
```

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/t-veera/mini-plm/main/install/windows/install.ps1" -OutFile "install.ps1"; powershell -ExecutionPolicy Bypass -File install.ps1
```

The script asks for a port and your server IP, then handles the rest. Open the address in your browser and the setup wizard walks you through creating your admin account.

→ [Full installation guide with Synology NAS, updating, and developer setup](Installation)

---

## Wiki contents

| Section | What's covered |
|---|---|
| [Installation](Installation) | Docker setup, environment variables, deployment options |
| [Using Mini-PLM](Using-Mini-PLM) | Creating products, organizing files, working with iterations and stages |
| [Supported file types](Supported-File-Types) | Every file format Mini-PLM can preview and how it renders |
| [Traceability matrix](Traceability-Matrix) | How the lineage graph works, and how to write docs it can index |
| [The IIL methodology](The-IIL-Methodology) | The Iterative Integration Loop framework |
| [Who IIL is for](The-IIL-Methodology#who-iil-is-for) | Team size and stage it fits, who should skip it, and when to graduate out |
| [IIL in practice](IIL-in-Practice) | A worked example: taking a product from I1 through Pv1 |
| [Architecture](Architecture) | Stack overview, service diagram, how the pieces fit together |
| [API reference](API-Reference) | REST endpoints for products, files, stages, iterations |
| [Configuration](Configuration) | Environment variables, CSRF, CORS, database options |
| [Roadmap](Roadmap) | What's shipped, what's in dev, and what's planned |
| [FAQ](FAQ) | Common questions and troubleshooting |

---

## Links

- **Repository:** [github.com/t-veera/mini-plm](https://github.com/t-veera/mini-plm)
- **Live demo:** [demo.mini-plm.com](https://demo.mini-plm.com)
- **Website:** [mini-plm.com](https://mini-plm.com)
- **Methodology blog:** [tveera.substack.com](https://tveera.substack.com)

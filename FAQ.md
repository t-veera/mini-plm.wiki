# FAQ

---

## General

**What is Mini-PLM?**

A self-hosted PLM tool for small and mid-size hardware teams. It combines file management, revision control, and cost tracking with the Iterative Integration Loop (IIL) methodology, organizing work into rapid iterations and formal stage-gate reviews.

**Who is it for?**

Teams building physical products across multiple domains: firmware, electronics, mechanical design. If you're currently using Google Drive, Slack, and spreadsheets to track product development, Mini-PLM replaces that with something structured.

**Is it free?**

Mini-PLM is self-hosted. You run it on your own hardware with no subscriptions or per-seat fees.

---

## Installation and deployment

**What are the minimum system requirements?**

[Docker Desktop](https://docs.docker.com/get-docker/) installed, at least 1 GB of RAM, and 2 GB of disk space. Actual disk usage depends on how many files you upload. Runs on Linux, macOS, Windows with Docker Desktop, and Synology NAS with Docker.

**Can I run it on a NAS?**

Yes. Works on Synology and similar NAS devices that support Docker. Images are built for `linux/amd64`.

**Can I run it without Docker?**

For development, yes. The backend is a standard Django app (it falls back to SQLite when `DATABASE_URL` isn't set) and the frontend is a Create React App project run through `react-app-rewired`. See the [Configuration](Configuration) page for setup instructions.

**How do I update?**

Run the update script for your platform:

```bash
# Linux
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/linux/update.sh | bash

# macOS
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/mac/update.sh | bash
```

For Windows, open PowerShell:
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/t-veera/mini-plm/main/install/windows/update.ps1" -OutFile "update.ps1"; powershell -ExecutionPolicy Bypass -File update.ps1
```

Files and database persist across updates.

**How do I actually start it? Is there an app to open?**

No. Mini-PLM runs in the background as Docker containers and you use it through a browser. Open the address the installer printed, which is <http://localhost:8080> with the defaults, or `http://YOUR-SERVER-IP:8080` if you gave it an IP. The first visit shows a setup wizard for creating your admin account; after that it's a normal login screen.

It starts with your machine, since the containers use `restart: unless-stopped`. On Windows and macOS that depends on Docker Desktop being set to start at login.

**Do I have to reinstall after a reboot?**

No. Nothing to run again. Docker restarts the containers by itself, so you just open the same address. The only requirement is that Docker itself starts: on Windows and macOS check *Docker Desktop → Settings → General → Start Docker Desktop when you sign in*, and on Linux run `sudo systemctl enable docker`.

**Can I put it on a different drive instead of C:?**

Yes. The installer asks where to keep your files before it does anything, and you can give it any path: `D:\mini-plm`, `/mnt/storage/mini-plm`, `/volume2/docker/mini-plm`. Press Enter for the default. The update script remembers the location, so it finds a custom install without being told. If it's an external drive, mount it before Docker starts.

**Can I get a taskbar or dock icon for it?**

Yes, through your browser. In Chrome: ⋮ → **Cast, save and share** → **Install page as app**. In Edge: ⋯ → **Apps** → **Install this site as an app**. In Safari: **File** → **Add to Dock**. It gets its own window and the Mini-PLM icon. See [Installation → Giving it a taskbar icon](Installation#giving-it-a-taskbar-icon).

**How do I stop or restart it?**

From your install directory (`~/mini-plm`, or `/volume1/docker/mini-plm` on a NAS):

```bash
docker compose -f docker-compose-prod.yml stop
docker compose -f docker-compose-prod.yml start
docker compose -f docker-compose-prod.yml restart
```

**How do I remove Mini-PLM from my system?**

From your install directory:

```bash
docker compose -f docker-compose-prod.yml down                    # stop and remove containers
docker rmi ghcr.io/t-veera/mini-plm:main-backend ghcr.io/t-veera/mini-plm:main-frontend
docker rmi nginx:alpine postgres:13-alpine                        # reclaim the disk space
docker compose -f docker-compose-prod.yml down -v                 # ALSO delete the database
```

Then delete the install directory. Copy `mpp_files` out first: it holds every file you ever uploaded, in the folder structure you built, and nothing above this point touches it. Deleting the folder is the only step that can lose your work.

See [Installation → Uninstalling](Installation#uninstalling) for the same thing with more explanation.

---

## Troubleshooting

**CSRF error on login (403).**

`CSRF_TRUSTED_ORIGINS` doesn't list the exact address you're opening Mini-PLM from.

**1. Open the file.** It's `docker-compose-prod.yml` in the directory you installed to. Default is `~/mini-plm/` (`%USERPROFILE%\mini-plm\` on Windows, `/volume1/docker/mini-plm/` on a NAS). Forgotten where you put it? `cat ~/.config/mini-plm/location`, or `Get-Content "$env:APPDATA\mini-plm\location.txt"` on Windows.

**2. Find the `environment:` block** under `backend:` and edit the `CSRF_TRUSTED_ORIGINS` line to include the address in your browser's address bar:

```yaml
  backend:
    environment:
      - CSRF_TRUSTED_ORIGINS=http://localhost:8080,http://192.168.1.50:8080
```

Comma-separated, no spaces. **Include the scheme** (`http://` or `https://`); this is the usual mistake. The port must match too, so `http://192.168.1.50` and `http://192.168.1.50:8080` are different origins as far as Django is concerned.

**3. Apply it** from that directory:

```bash
docker compose -f docker-compose-prod.yml up -d
```

Use `up -d`, not `restart`. Environment variables are only read when a container is created, so a restart re-runs the old values and nothing changes.

**Backend won't start / "db unhealthy" in logs.**

The backend waits for PostgreSQL to pass its health check. Check `docker compose -f docker-compose-prod.yml logs db`. Common causes: port 5432 conflict, insufficient disk space, or a corrupted `postgres_data` volume (delete and recreate if starting fresh).

**Files upload but no preview.**

Usually means the Nginx media mount and backend file storage are pointing to different locations. Both must mount the same `mpp_files` directory:

- Backend: `./mpp_files:/app/mpp_files`
- Nginx: `./mpp_files:/var/www/media:ro`

Check that both paths in `docker-compose-prod.yml` match.

**Blank 3D viewer for STL/STEP files.**

The 3D viewer needs WebGL. Make sure hardware acceleration is on in your browser settings. Also check the browser console (F12) for failed network requests on the file URL.

**Setup wizard doesn't appear.**

It only shows when the database has zero users. If you've already set up, you'll see the login screen. To reset, delete the `postgres_data` volume and restart. Or create a user manually:

```bash
docker compose -f docker-compose-prod.yml exec backend python manage.py createsuperuser
```

---

## Usage

**Can multiple people use it at the same time?**

Yes. The admin can register additional users. Everyone shares the same product data.

**Is there a file size limit?**

No hard limit in Mini-PLM itself. The practical ceiling is your Nginx `client_max_body_size` setting and available disk space. For files over 500 MB, you may need to bump the Nginx upload limit.

**Can I organize files into folders within an iteration?**

Not yet. Files within a container are a flat list right now. The organizational structure comes from the iteration/stage hierarchy. File grouping and sorting within containers is on the [roadmap](Roadmap).

**What happens if I upload a file with the same name?**

It becomes a new revision. v2.0, v3.0, etc. The previous versions stay accessible through the revision selector. This is intentional: automatic version control without naming files `design_v2_final_FINAL.step`.

**Can I export my data?**

All files are regular files in `./mpp_files` on your host. Back up that directory whenever you want. Database backups via `pg_dump`. Structured export (BOM to CSV, stage gate reports to PDF) is planned.

---

## Methodology

**Do I have to follow IIL?**

No. Mini-PLM is designed around IIL, but you can use it however you want. Some teams use iterations only, some use a single stage as a "released files" bucket. It adapts.

**What's the difference between an iteration and a stage?**

An iteration (💿) is where you do work: a build-test-learn cycle. A stage (⛩) is where you stop and review: consolidate, assess, decide. Iterations are sprints, stages are milestone reviews.

**Can I have more than 3 stages?**

Yes. S1/S2/S3 is the typical IIL pattern, but create as many stages and iterations as the product needs.

**Who should approve a stage gate?**

Someone independent of the work, and familiar enough with it to have an opinion worth hearing. On a team of three to ten, that's almost always external — an advisor, a clinical collaborator, a mentor, a supplier you work with regularly. Independence on its own isn't enough: an approver seeing the project for the first time at the gate will either sign anything or block on a misunderstanding, and neither is a review. Pick someone with periodic exposure to the project, and if you can't, brief them before the meeting rather than during it.

**Does every engineering stream need work in every iteration?**

No. A mechanical stream with nothing to do in a firmware-heavy iteration is a correctly scoped iteration, not a gap. Streams will carry very different amounts of work in the same iteration. What IIL asks for is that the active streams run in parallel, not that every stream is always active — and inventing work to make a stream look busy costs you money and closing time for nothing.

**An exit criterion has failed three times. Is the design broken?**

Check the criterion before you assume it's the device. A test can fail because the hardware fell short, or because the number it was measured against was wrong — unsourced, unachievable, or measuring the wrong quantity. Those need opposite responses, and the second one looks exactly like the first from the outside. Every gate opened by a failure has to answer "is this criterion still valid?" and record the answer. If it wasn't valid, that's a requirement defect, not a pivot, and the iteration re-runs against the corrected number.

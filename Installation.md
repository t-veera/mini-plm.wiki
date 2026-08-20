# Installation

Mini-PLM runs as a Docker stack with four services: a React frontend, a Django backend, a PostgreSQL database, and an Nginx reverse proxy.

Each platform has a one-liner install script that handles everything. The script will ask for a port number and your server's IP address, then set up the rest. Once it finishes, open the address in your browser and the setup wizard walks you through creating your admin account.

---

## Prerequisites

| | Requirement |
|---|---|
| **Docker** | [Docker Desktop](https://docs.docker.com/get-docker/) on macOS and Windows. On a Linux server, Docker Engine with the Compose plugin is enough. Desktop isn't required. |
| **Python 3** | The installer uses it to unpack the release and generate your `SECRET_KEY`. Preinstalled on macOS, most Linux distributions and Synology DSM. On Windows, install from [python.org](https://www.python.org/downloads/) and tick **Add python.exe to PATH**. |
| **curl** | Linux, macOS and Synology only. Preinstalled nearly everywhere. |

> **Windows:** run `python --version` before installing. If it opens the Microsoft Store instead of printing a version, an App Execution Alias is shadowing a real install. Disable it under *Settings → Apps → Advanced app settings → App execution aliases*. Left in place, the installer can't generate a secret key and the backend starts with an empty one.

Everything else (PostgreSQL, Nginx and the app) runs in containers pulled from [GHCR](https://github.com/t-veera/mini-plm/pkgs/container/mini-plm). Nothing is installed system-wide, and the images are public, so no login or token is needed.

---

## Linux

**Install:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/linux/install.sh | bash
```

**Update:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/linux/update.sh | bash
```

---

## macOS

**Install:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/mac/install.sh | bash
```

**Update:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/mac/update.sh | bash
```

---

## Windows

Open PowerShell and run:

**Install:**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/t-veera/mini-plm/main/install/windows/install.ps1" -OutFile "install.ps1"; powershell -ExecutionPolicy Bypass -File install.ps1
```

**Update:**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/t-veera/mini-plm/main/install/windows/update.ps1" -OutFile "update.ps1"; powershell -ExecutionPolicy Bypass -File update.ps1
```

---

## Synology NAS

SSH into your NAS and run:

**Install:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/synology-nas/install.sh | bash
```

**Update:**
```bash
curl -sSL https://raw.githubusercontent.com/t-veera/mini-plm/main/install/synology-nas/update.sh | bash
```

> Make sure SSH is enabled on your NAS before running. Go to **DSM > Control Panel > Terminal & SNMP > Terminal** and enable SSH.

---

## Opening it for the first time

**There is no application to launch and no icon to click.** Mini-PLM is a web app running in the background as Docker containers, and you use it through a browser.

1. **Open your browser** at the address the installer printed when it finished. With the defaults that's <http://localhost:8080>. If you gave it a server or NAS IP, use `http://YOUR-IP:8080`, and anyone on the same network can open that same address.
2. **Create the admin account.** On the very first visit Mini-PLM sees that no users exist and shows a setup wizard rather than a login screen. It asks for a username, email and password, creates a sample product so you have something to poke at, and logs you in.
3. **Log in.** From then on the same address shows the normal login screen.

If the page doesn't load, Docker is usually still starting. Wait thirty seconds and refresh.

<!-- TODO: Add screenshot of the setup wizard -->
<!-- ![Setup Wizard](images/setup-wizard.png) -->

---

## Giving it a taskbar icon

Mini-PLM lives at a URL, so your browser can turn it into something that launches like a normal desktop app: its own window, the Mini-PLM icon, no address bar.

| Browser | How |
|---|---|
| **Chrome** | Open Mini-PLM, then ⋮ → **Cast, save and share** → **Install page as app**. Older versions: ⋮ → **More tools** → **Create shortcut**, tick **Open as window**. |
| **Edge** | Open Mini-PLM, then ⋯ → **Apps** → **Install this site as an app**. |
| **Safari** | Open Mini-PLM, then **File** → **Add to Dock**. |
| **Firefox** | No app install. Bookmark it, or right-click the tab and choose **Pin Tab**. |

Chrome and Edge offer to pin it to the taskbar afterwards, and it turns up in the Start menu or Launchpad like any other program. The icon comes from the app's own manifest, so you get the torii mark rather than a generic globe.

This only makes a shortcut. Mini-PLM runs in the background regardless, and the shortcut neither starts nor stops it.

---

## Choosing where it installs

The installer asks where to keep your files before it does anything else. This directory holds every file you upload, so put it where you have room and where your backups already run. It does not have to be on your system drive.

```
D:\mini-plm                     Windows, second drive
/mnt/storage/mini-plm           Linux, a mounted data disk
/Volumes/Work/mini-plm          macOS, an external drive
/volume2/docker/mini-plm        Synology, whichever volume has the space
```

Paths with spaces are fine, and `~` works. The installer records the location, so the update script finds it later without asking. If you press Enter you get these defaults:

| Platform | Install directory | Your files |
|---|---|---|
| Linux / macOS | `~/mini-plm` | `~/mini-plm/mpp_files` |
| Windows | `%USERPROFILE%\mini-plm` | `%USERPROFILE%\mini-plm\mpp_files` |
| Synology NAS | `/volume1/docker/mini-plm` | `/volume1/docker/mini-plm/mpp_files` |

`mpp_files` is the one to back up. It holds every uploaded file in the folder structure you built, and it reads fine with or without Mini-PLM running.

> **On an external drive:** mount it before Docker starts, or the containers come up against an empty folder. On Windows and macOS you may also need to add the location under *Docker Desktop → Settings → Resources → File sharing*.

---

## After a reboot

**You don't install or run anything again.** All four containers use `restart: unless-stopped`, so Docker brings them back on its own when the machine comes up. Open the same address and carry on.

The only dependency is Docker itself starting. On Windows and macOS that means Docker Desktop launching at login, which is the default: check *Settings → General → Start Docker Desktop when you sign in*. On Linux, `sudo systemctl enable docker`. Nothing runs while Docker is closed.

If the page doesn't load after a restart, Docker is usually still coming up. Wait, refresh, and if it still fails run `docker compose -f docker-compose-prod.yml ps` in your install directory to see what the containers are doing.

---

## Day to day

To control it by hand, open a terminal in your install directory:

```bash
docker compose -f docker-compose-prod.yml ps       # is it running?
docker compose -f docker-compose-prod.yml stop     # stop it
docker compose -f docker-compose-prod.yml start    # start it again
docker compose -f docker-compose-prod.yml restart  # restart it
docker compose -f docker-compose-prod.yml logs -f  # watch the logs
```

The same containers appear in the Docker Desktop dashboard grouped under `mini-plm`, if you prefer buttons.

---

## Uninstalling

Run these from your install directory. **None of them touch your uploaded files**, because `mpp_files` is a plain folder on your disk rather than something Docker owns.

**1. Stop and remove the containers.** Your database survives this.

```bash
docker compose -f docker-compose-prod.yml down
```

**2. Remove the images** to reclaim the disk space.

```bash
docker rmi ghcr.io/t-veera/mini-plm:main-backend ghcr.io/t-veera/mini-plm:main-frontend
docker rmi nginx:alpine postgres:13-alpine
```

**3. Delete the database.** Only if you're certain. This permanently removes revision history, users, quantities and prices.

```bash
docker compose -f docker-compose-prod.yml down -v
```

**4. Delete the install directory**, once you've copied `mpp_files` somewhere safe.

> **Copy `mpp_files` out before deleting the folder.** It holds every file you ever uploaded, in the structure you built, and opens in any file manager without Mini-PLM. Step 4 is the only step here that can lose your work.

To reinstall later, run the same install command again. Point it at a directory where you've restored `mpp_files` and your files come back with it.

---

## For developers

```bash
git clone https://github.com/t-veera/mini-plm.git
cd mini-plm
docker compose up --build
```

`docker-compose.yml` and `docker-compose.override.yml` are merged automatically, so there's no `-f` flag. This builds the images locally rather than pulling them, bind-mounts the source, and puts Nginx in front so the app is on <http://localhost>.

The React frontend hot-reloads on save. The Django backend runs under gunicorn, so Python changes need `docker compose restart backend` before they take effect.

---

## Changing settings after installation

Every setting below lives in one file: **`docker-compose-prod.yml`, in the directory you chose during install.**

**Finding that file.** If you took the default it is `~/mini-plm/docker-compose-prod.yml`, or `%USERPROFILE%\mini-plm\docker-compose-prod.yml` on Windows, or `/volume1/docker/mini-plm/docker-compose-prod.yml` on a NAS. If you chose somewhere else and can't remember, the installer wrote it down:

```bash
cat ~/.config/mini-plm/location          # Linux, macOS, Synology
```
```powershell
Get-Content "$env:APPDATA\mini-plm\location.txt"    # Windows
```

**Opening it.** It is a plain text file. Any editor works: `nano docker-compose-prod.yml`, VS Code, Notepad. The settings sit under `backend:` → `environment:`, as a list of `- NAME=value` lines:

```yaml
  backend:
    platform: linux/amd64
    image: ghcr.io/t-veera/mini-plm:main-backend
    volumes:
      - ./mpp_files:/app/mpp_files
      - static_volume:/app/staticfiles
    expose:
      - "8000"
    environment:                                    # <-- the block you want
      - DEBUG=False
      - DJANGO_ALLOWED_HOSTS=*
      - DATABASE_URL=postgres://postgres:postgres@db:5432/mini_plm
      - CSRF_TRUSTED_ORIGINS=http://localhost,http://127.0.0.1,http://192.168.1.50:8080
      - SECRET_KEY=a-long-random-string-the-installer-generated
```

Edit a value in place, or add a new `- NAME=value` line to that list. Keep the indentation identical to the lines around it: YAML cares, and a misaligned line stops the container from starting.

**Applying the change.** Nothing takes effect until you recreate the container. From the same directory:

```bash
docker compose -f docker-compose-prod.yml up -d
```

`restart` is not enough on its own, because environment variables are read when a container is created. `up -d` notices the file changed and replaces the container. Your data is untouched by this.

---

## Environment variables

All of these live in the `environment:` block described above.

| Variable | Default | Description |
|---|---|---|
| `DEBUG` | `False` | Django debug mode. Keep `False` in production. |
| `DJANGO_ALLOWED_HOSTS` | `*` | Comma-separated hostnames. Restrict to your actual domain in production. |
| `DATABASE_URL` | `postgres://postgres:postgres@db:5432/mini_plm` | PostgreSQL connection string. |
| `CSRF_TRUSTED_ORIGINS` | Set by installer based on your IP/port | Origins allowed to make authenticated requests. Must include your actual domain if deploying behind a reverse proxy. |
| `CSRF_COOKIE_SECURE` | `False` | Set to `True` if serving over HTTPS. |
| `SESSION_COOKIE_SECURE` | `False` | Set to `True` if serving over HTTPS. |
| `POSTGRES_PASSWORD` | `postgres` | Database password. Change this for anything beyond local testing. |
| `SECRET_KEY` | Generated by installer | Django secret key. Each install script generates a unique key automatically. |

---

## Deploying on a custom domain

Say you're putting Mini-PLM at `https://plm.yourcompany.com`. Open `docker-compose-prod.yml` in your install directory (see [Changing settings after installation](#changing-settings-after-installation) if you're not sure where that is) and find the `environment:` block under `backend:`.

**Change this:**

```yaml
    environment:
      - DEBUG=False
      - DJANGO_ALLOWED_HOSTS=*
      - DATABASE_URL=postgres://postgres:postgres@db:5432/mini_plm
      - CSRF_TRUSTED_ORIGINS=http://localhost,http://127.0.0.1,http://192.168.1.50:8080
      - SECRET_KEY=your-generated-key
```

**To this:**

```yaml
    environment:
      - DEBUG=False
      - DJANGO_ALLOWED_HOSTS=plm.yourcompany.com
      - DATABASE_URL=postgres://postgres:postgres@db:5432/mini_plm
      - CSRF_TRUSTED_ORIGINS=https://plm.yourcompany.com
      - CSRF_COOKIE_SECURE=True
      - SESSION_COOKIE_SECURE=True
      - SECRET_KEY=your-generated-key
```

Three things worth getting right:

* **Include the scheme.** `https://plm.yourcompany.com`, not `plm.yourcompany.com`. Django rejects an origin without one, and this is the single most common cause of a 403 on login.
* **Only set the two `_SECURE` lines if you actually serve HTTPS.** They tell the browser to send cookies over HTTPS only, so on a plain `http://` site they lock you out of your own login.
* **Leave `SECRET_KEY` alone.** Changing it logs everybody out.

Then apply it and point your reverse proxy or load balancer at the Nginx container on the port you chose during installation:

```bash
docker compose -f docker-compose-prod.yml up -d
```

If login now returns a 403, the origin in the error and the one in `CSRF_TRUSTED_ORIGINS` differ somewhere: scheme, port, or a `www.` prefix. They have to match exactly.

---

## File storage

All uploaded files live in `./mpp_files` in your Mini-PLM directory, bind-mounted into both the backend (for writes) and Nginx (for serving). This directory is your persistent storage. **Back it up.**

If Mini-PLM shuts down, gets uninstalled, or you just stop using it, your files are still sitting in that folder exactly where you put them. That's the point of self-hosting.

PostgreSQL data is in the `postgres_data` named volume. To back up the database:

```bash
docker compose -f docker-compose-prod.yml exec db pg_dump -U postgres mini_plm > backup.sql
```

---

## Self-hosting notes

**Synology NAS:** Use named Docker volumes rather than bind mounts to Synology-managed folders to avoid permission issues.

**Render free tier:** The demo runs on Render's free tier, kept warm by UptimeRobot pings every 5 minutes. Render's free PostgreSQL has a 90-day expiry. Set a calendar reminder to recreate the database before it drops.

**Oracle Cloud Always Free:** The strongest free option for a persistent always-on deployment, but it requires ARM image builds which are not currently supported. ARM support is on the [roadmap](Roadmap).

---

## Troubleshooting

**Container won't start / unhealthy db:**
The backend waits for PostgreSQL's health check before starting. Check database logs with `docker compose -f docker-compose-prod.yml logs db`.

**CSRF errors on login:**
Your `CSRF_TRUSTED_ORIGINS` doesn't include the URL you're accessing Mini-PLM from. Add it to the environment variable in `docker-compose-prod.yml`, including the scheme (`http://` or `https://`). Restart the stack.

**Files upload but don't preview:**
Make sure the `mpp_files` bind mount is consistent across backend and nginx services. Both need to point to the same directory.

→ [More in the FAQ](FAQ)

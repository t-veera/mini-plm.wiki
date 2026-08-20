# Configuration

Mini-PLM is configured through environment variables, and every one of them lives in a single file.

## The file you edit

**`docker-compose-prod.yml`, in the directory you chose when you installed.**

If you took the default that's `~/mini-plm/docker-compose-prod.yml`, `%USERPROFILE%\mini-plm\docker-compose-prod.yml` on Windows, or `/volume1/docker/mini-plm/docker-compose-prod.yml` on a NAS. If you picked somewhere else and can't remember, the installer recorded it:

```bash
cat ~/.config/mini-plm/location          # Linux, macOS, Synology
```
```powershell
Get-Content "$env:APPDATA\mini-plm\location.txt"    # Windows
```

It's a plain text file, so any editor will do. Backend settings sit under `backend:` → `environment:` as a list of `- NAME=value` lines; database settings sit under `db:` → `environment:`. Match the surrounding indentation exactly, because YAML is whitespace-sensitive and a misaligned line stops the container starting.

**After any change**, from that same directory:

```bash
docker compose -f docker-compose-prod.yml up -d
```

A plain `restart` won't do it. Environment variables are read when a container is created, so the container has to be recreated. `up -d` sees the file changed and does exactly that, leaving your data alone.

---

## Environment variables

### Backend

| Variable | Default | Description |
|---|---|---|
| `DEBUG` | `False` | Django debug mode. Keep this off in production; it exposes stack traces. |
| `DJANGO_ALLOWED_HOSTS` | `*` | Comma-separated hostnames the server responds to. Lock this down in production. |
| `DATABASE_URL` | `postgres://postgres:postgres@db:5432/mini_plm` | Full PostgreSQL connection string. Change the password for real deployments. |
| `CSRF_TRUSTED_ORIGINS` | *(empty)* | Origins allowed to make authenticated requests. Must include the scheme (e.g., `https://plm.yourcompany.com`). Without this, login and API calls from the browser fail with 403. |
| `CSRF_COOKIE_SECURE` | `False` | Set `True` when serving over HTTPS. |
| `SESSION_COOKIE_SECURE` | `False` | Set `True` when serving over HTTPS. |

### Database

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_USER` | `postgres` | Database superuser name. |
| `POSTGRES_PASSWORD` | `postgres` | Database password. Change this. |
| `POSTGRES_DB` | `mini_plm` | Database name. |

---

## CORS

By default, all origins are allowed (`CORS_ALLOW_ALL_ORIGINS = True`). This is fine when frontend and backend are served through the same Nginx proxy, which is the default Docker Compose setup.

If you're running the backend separately or behind a different proxy, you may need to tighten this in the Django settings.

---

## HTTPS

The Docker Compose file ships HTTP-only. Two ways to add HTTPS:

**External reverse proxy (easier).** Put Caddy, Traefik, or your hosting provider's load balancer in front of the Nginx container. Then edit the `backend:` → `environment:` block of `docker-compose-prod.yml` so it reads:

```yaml
  backend:
    environment:
      - DEBUG=False
      - DJANGO_ALLOWED_HOSTS=plm.yourcompany.com
      - DATABASE_URL=postgres://postgres:postgres@db:5432/mini_plm
      - CSRF_TRUSTED_ORIGINS=https://plm.yourcompany.com
      - CSRF_COOKIE_SECURE=True
      - SESSION_COOKIE_SECURE=True
      - SECRET_KEY=leave-your-existing-key-here
```

Then `docker compose -f docker-compose-prod.yml up -d`.

Only add the two `_SECURE` lines once HTTPS actually works. They stop the browser sending cookies over plain HTTP, so setting them too early locks you out of your own login screen.

**Modify Nginx directly.** Add SSL certificate volumes and update the Nginx config to listen on 443.

---

## Using an external database

To point at an existing PostgreSQL instance:

1. Remove the `db` service from `docker-compose-prod.yml`.
2. Update `DATABASE_URL` on the backend to point to your external database.
3. Remove `depends_on: db` from the backend.

---

## Backups

```bash
# Dump
docker compose -f docker-compose-prod.yml exec db pg_dump -U postgres mini_plm > backup_$(date +%Y%m%d).sql

# Restore
docker compose -f docker-compose-prod.yml exec -T db psql -U postgres mini_plm < backup.sql
```

---

## File storage location

Uploaded files live in `./mpp_files` on the host, mapped into the backend at `/app/mpp_files` and into Nginx at `/var/www/media`. To change it, update the bind mount in both services:

```yaml
backend:
  volumes:
    - /your/custom/path:/app/mpp_files

nginx:
  volumes:
    - /your/custom/path:/var/www/media:ro
```

---

## Changing the port

The installer sets this for you, defaulting to `8080`. To change it afterwards, two places in `docker-compose-prod.yml` have to agree.

**First**, the `nginx:` service near the top of the file. Change only the number on the **left** of the colon: that is the port on your machine. The `80` on the right is inside the container and stays as it is.

```yaml
  nginx:
    image: nginx:alpine
    ports:
      - "9000:80"        # was "8080:80"
```

**Second**, the `backend:` → `environment:` block, so the new port is a trusted origin. Django compares the whole origin including the port, so a mismatch here is a 403 on login and nothing else:

```yaml
      - CSRF_TRUSTED_ORIGINS=http://localhost:9000,http://192.168.1.50:9000
```

Then apply it:

```bash
docker compose -f docker-compose-prod.yml up -d
```

Mini-PLM is now on `http://localhost:9000`. If you made a browser shortcut, update it too, since it points at the old port.

---

## Development mode

Most development happens in Docker. See [Installation → For developers](Installation#for-developers). To run the two halves directly on your machine instead, the backend falls back to SQLite when `DATABASE_URL` isn't set:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Run these from the **repository root**, not from `mpp_backend/`. That directory is the Django settings package (`settings.py`, `urls.py`, `wsgi.py`), while `manage.py` and `requirements.txt` live at the root.

Frontend dev server:

```bash
cd mpp_frontend
npm install
npm start
```

The frontend proxies API requests to `http://localhost:8000` in development.

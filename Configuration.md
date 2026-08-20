# Configuration

Mini-PLM is configured through environment variables in the Docker Compose file.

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

**External reverse proxy (easier).** Put Caddy, Traefik, or your hosting provider's load balancer in front of the Nginx container. Then set:

```yaml
environment:
  - CSRF_TRUSTED_ORIGINS=https://plm.yourcompany.com
  - CSRF_COOKIE_SECURE=True
  - SESSION_COOKIE_SECURE=True
```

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

Default is port 80. Change it in the Nginx port mapping:

```yaml
nginx:
  ports:
    - "8080:80"
```

Update `CSRF_TRUSTED_ORIGINS` to match:

```yaml
- CSRF_TRUSTED_ORIGINS=http://localhost:8080
```

---

## Development mode

Most development happens in Docker — see [Installation → For developers](Installation#for-developers). To run the two halves directly on your machine instead, the backend falls back to SQLite when `DATABASE_URL` isn't set:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Run these from the **repository root**, not from `mpp_backend/` — that directory is the Django settings package (`settings.py`, `urls.py`, `wsgi.py`), while `manage.py` and `requirements.txt` live at the root.

Frontend dev server:

```bash
cd mpp_frontend
npm install
npm start
```

The frontend proxies API requests to `http://localhost:8000` in development.

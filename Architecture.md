# Architecture

Mini-PLM is a four-service Docker stack: React frontend, Django REST backend, PostgreSQL database, and Nginx reverse proxy.

---

## Service diagram

```
                    ┌─────────────────┐
                    │   Browser        │
                    │   (Port 80)      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │     Nginx        │
                    │  (reverse proxy) │
                    └──┬──────────┬───┘
                       │          │
              /api/*   │          │   /*
              /media/* │          │
                       │          │
              ┌────────▼───┐  ┌──▼──────────┐
              │  Backend    │  │  Frontend    │
              │  (Django)   │  │  (React)     │
              │  Port 8000  │  │  Port 80     │
              └──────┬─────┘  └──────────────┘
                     │
              ┌──────▼──────┐
              │  PostgreSQL  │
              │  Port 5432   │
              └─────────────┘
```

---

## Services

**Nginx** (`nginx:alpine`) is the single entry point. Routes `/api/*` and `/media/*` to the backend, everything else to the frontend. Also serves uploaded files directly from the `mpp_files` directory and Django static files from `static_volume`.

**Backend** (`ghcr.io/t-veera/mini-plm:main-backend`) is Django 4.2 with Django REST Framework, running behind Gunicorn. Handles all business logic: authentication, product/stage/iteration management, file uploads, revision tracking. The main app is `files`, containing models, views, and serializers for Products, Stages, Iterations, Files, and FileRevisions. Auth is in `files.auth_views`, using session-based authentication with CSRF. The traceability matrix's markdown parser, graph builder, and status/inheritance logic live in `files/traceability/` (`parse.py`, `extract.py`, `doctypes.py`, `graph.py`, `status.py`, `inherit.py`), exposed through `files/trace_views.py`.

**Frontend** (`ghcr.io/t-veera/mini-plm:main-frontend`) is a React SPA built with Vite and Bootstrap (dark theme). Communicates with the backend via REST API. Handles file preview rendering, 3D viewing (Three.js), and all user interactions.

**Database** (`postgres:13-alpine`) stores all products, files, revisions, stages, iterations, and user accounts. The backend waits for PostgreSQL's health check before starting, via Docker Compose's `service_healthy` condition.

---

## Data model

```
Product
├── has many → Stage (S1, S2, S3, ...)
├── has many → Iteration (I1, I2, I3, ...)
│
├── Stage
│   └── has many → File
│
└── Iteration
    └── has many → File
        ├── has many → FileRevision (v1.0, v2.0, ...)
        └── has many → Child Files
```

**Product** is the top-level entity. Owns stages and iterations.

**Stage** is a formal review container. Auto-labeled S1, S2, etc.

**Iteration** is a development cycle container. Auto-labeled I1, I2, etc.

**File** belongs to a stage or iteration. Tracks name, status, quantity, price, and container association.

**FileRevision** is a version of a file. Stores the physical file, revision number, change description, and timestamp.

**TraceNode / TraceEdge** back the traceability matrix. A `TraceNode` is one parsed item (a requirement, architecture block, risk, spec, or test) — its tag, doc type, title, subsystem, source file/line, and pass/fail result where relevant. A `TraceEdge` is a directed link (parent → child) between two nodes, built from the "satisfies / verifies / mitigates / ..." references authors write in their markdown. Status (green/yellow/red) is derived at read time by walking edges from each node to see whether it reaches a passing test in or before its own container. It isn't stored on the node itself.

**TraceMatrixPreference** persists each user's column selection, status filter, and subsystem filter for the matrix view, per product/container.

---

## Authentication flow

Mini-PLM uses session-based authentication with CSRF tokens.

1. On first load, the frontend requests a CSRF token from `/api/csrf/`.
2. Login form POSTs credentials to `/api/auth/login/`.
3. Django creates a session. Session cookie is set with `SameSite=Lax`.
4. All subsequent API requests include the CSRF token in `X-CSRFToken` and the session cookie.

The setup wizard flow: frontend checks `/api/initial-setup/` on load. If no users exist, it shows the wizard instead of the login page. The wizard POSTs to the same endpoint to create the first admin user.

---

## File storage

Uploaded files are stored at `/app/mpp_files` inside the backend container, mapped to `./mpp_files` on the host. Nginx also mounts this directory read-only to serve files without going through Django.

```
mpp_files/
└── product_{id}_{name}/
    ├── iteration_{id}/
    │   ├── filename_v1.ext
    │   └── filename_v2.ext
    └── stage_{id}/
        └── filename_v1.ext
```

---

## CI/CD

Images are built via GitHub Actions and published to the GitHub Container Registry (GHCR):

- `ghcr.io/t-veera/mini-plm:main-backend`
- `ghcr.io/t-veera/mini-plm:main-frontend`

Commits to `main` trigger automatic image builds. Images are `linux/amd64`.

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Bootstrap, Three.js, ReactMarkdown, Axios |
| Backend | Django 4.2, Django REST Framework, Gunicorn |
| Database | PostgreSQL 13 |
| Reverse proxy | Nginx (Alpine) |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions → GHCR |
| File previews | Three.js (3D), ReactMarkdown (markdown), native browser (PDF, images) |

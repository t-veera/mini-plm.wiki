# API reference

Mini-PLM has a REST API built with Django REST Framework. All endpoints are under `/api/` and need session authentication unless noted.

---

## Authentication

**POST `/api/auth/login/`** — Log in. Sets a session cookie.

```json
{ "username": "admin", "password": "your-password" }
```

Returns the user object on success (200), or 401 on bad credentials.

**POST `/api/auth/logout/`** — End the session. Requires authentication.

**GET `/api/auth/check/`** — Check if the current session is authenticated. No auth required. Returns `{ "authenticated": true/false }` and user details if logged in.

**POST `/api/auth/register/`** — Create a new user. Only admins (is_staff) can do this.

```json
{ "username": "engineer1", "password": "secure-password", "email": "eng@company.com", "is_staff": false }
```

**GET `/api/csrf/`** — Sets the CSRF cookie. Call this before making authenticated requests from a new session.

---

## Initial setup

**GET `/api/initial-setup/`** — Returns `{ "needs_setup": true }` if no users exist.

**POST `/api/initial-setup/`** — Creates the first admin user. Only works when the database has zero users.

```json
{ "username": "admin", "email": "admin@example.com", "password": "your-password" }
```

---

## Products

**GET `/api/products/`** — List all products, including their stages and iterations.

**POST `/api/products/`** — Create a product.
```json
{ "name": "Solar Mill Controller", "description": "Optional description" }
```

**GET `/api/products/{id}/`** — Single product with stages and iterations.

**PATCH `/api/products/{id}/`** — Update name or description.

**DELETE `/api/products/{id}/`** — Delete a product.

---

## Stages

**GET `/api/stages/`** — List all stages across all products.

**POST `/api/stages/`** — Create a stage.
```json
{ "product": 1, "name": "Stage 1", "type": "workflow", "color": "#007bff" }
```
The backend auto-assigns the label (S1, S2, etc.) based on existing stages in the product.

**GET `/api/stages/{id}/`** — Single stage.

**GET `/api/stages/{id}/files/`** — Files in this stage.

**DELETE `/api/stages/{id}/`** — Delete a stage. Only works if it's empty.

---

## Iterations

**GET `/api/iterations/`** — List all iterations.

**POST `/api/iterations/`** — Create an iteration.
```json
{ "product": 1, "name": "Iteration 1", "type": "design", "color": "#28a745" }
```

**GET `/api/iterations/{id}/`** — Single iteration.

**GET `/api/iterations/{id}/files/`** — Files in this iteration.

**DELETE `/api/iterations/{id}/`** — Delete an iteration. Only works if empty.

---

## Files

**GET `/api/files/`** — List all files.

**POST `/api/files/`** — Upload a file. Uses `multipart/form-data`.

| Field | Required | Description |
|---|---|---|
| `uploaded_file` | Yes | The file |
| `original_name` | Yes | Original filename |
| `stage_id` | Conditional | Stage ID (if uploading to a stage) |
| `iteration_id` | Conditional | Iteration ID (if uploading to an iteration) |
| `is_child_file` | No | `"true"` or `"false"` (default: `"false"`) |
| `change_description` | No | What changed in this revision |
| `status` | No | `"in_work"`, `"review"`, or `"released"` |
| `quantity` | No | Quantity (default: 1) |

If a file with the same name already exists in the target container, the backend creates a new revision automatically.

**GET `/api/files/{id}/`** — File metadata.

**PATCH `/api/files/{id}/`** — Update status, quantity, price, or move to a different container.
```json
{ "status": "released" }
```
To move a file:
```json
{ "stage_id": 5 }
```

**DELETE `/api/files/{id}/`** — Delete a file and all its revisions.

---

## File revisions

**GET `/api/file-revisions/`** — List all revisions.

**GET `/api/file-revisions/{id}/`** — Single revision.

---

## Traceability

**GET `/api/products/{product_id}/traceability/`** — The traceability graph as of one container. Read-only; the index is built when files are uploaded and by the `parse_traceability` management command.

Scope query params, in precedence order:

| Param | Example | Notes |
|---|---|---|
| `container` | `?container=iteration:3` | General form — `stage:{id}` or `iteration:{id}` |
| `iteration` | `?iteration=3` | Iteration pk |
| `iteration_number` | `?iteration_number=2` | Iteration number within the product |
| *(none)* | | Defaults to the newest container in IIL order |

Returns nodes, edges, per-status counts, and the subsystems present in scope.

**GET `/api/products/{product_id}/traceability/preference/`** — The signed-in user's saved matrix layout (columns, status filter, subsystem filter) for this product. Synthesises the default (all 6 columns, `status_filter: "all"`, no subsystem filter) if the user has never saved one.

**PUT `/api/products/{product_id}/traceability/preference/`** — Save the layout.
```json
{ "columns": ["PRD", "ARCH", "RISK", "SRS"], "status_filter": "all", "subsystem_filter": [] }
```
`columns` must hold 2–6 entries from `PRD`, `ARCH`, `RISK`, `SRS`, `VERIF`, `VAL`, no repeats. `status_filter` is one of `all`, `errors`, `unmitigated`.

---

## Headers

All authenticated requests need:

| Header | Value |
|---|---|
| `X-CSRFToken` | CSRF token from the `csrftoken` cookie |
| `Cookie` | Session cookie (set automatically by the browser) |
| `Content-Type` | `application/json` for JSON, omit for file uploads |

---

## Errors

Standard HTTP codes. Error body:
```json
{ "error": "Description of what went wrong" }
```

| Code | Meaning |
|---|---|
| 400 | Missing or invalid fields |
| 401 | Not authenticated |
| 403 | Insufficient permissions |
| 404 | Not found |
| 500 | Server error |

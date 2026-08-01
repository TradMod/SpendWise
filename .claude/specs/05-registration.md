# Spec: Registration

## Overview
This step implements the account creation flow for SpendWise. Currently `GET /register` renders the form but there is no POST handler to process it — submitting the form does nothing. This step wires the existing `register.html` form up to a real handler that validates input, hashes the password, inserts a new row into `users`, starts a session, and redirects the new user into the app. It builds directly on the database layer completed in the `database-steup` step.

## Depends on
- `database-steup` (users table, `get_db()`, `init_db()` — already implemented in `database/db.py`)

## Routes
- `POST /register` — accepts `name`, `email`, `password` form fields; validates, hashes password, inserts user, starts session, redirects to `/profile` — public
- `GET /register` — already exists (renders `register.html`); no change needed except optionally re-rendering with an `error` on validation failure

## Database changes
No database changes. `users` table already has the required columns (`id`, `name`, `email`, `password_hash`, `created_at`) per `database/db.py`. Registration only performs `INSERT` against the existing schema.

## Templates
- **Create:** none
- **Modify:** `templates/register.html` — no structural changes required; it already POSTs to `/register` with the correct field names (`name`, `email`, `password`) and already renders `{{ error }}` when passed, so the new handler can reuse it as-is for both success (redirect) and failure (re-render with error) paths

## Files to change
- `app.py` — replace the placeholder `GET /register` route with a `GET`/`POST` handler pair (or a single route accepting both methods) that:
  - On `POST`: reads `name`, `email`, `password` from `request.form`
  - Validates all three are present and non-empty, email looks valid, password length ≥ 8
  - Checks `email` isn't already registered (catch the `UNIQUE` constraint or pre-check with a `SELECT`)
  - Hashes the password with `werkzeug.security.generate_password_hash`
  - Inserts the new user via a parameterized `INSERT`
  - Sets `session["user_id"]` (requires `app.secret_key` to be configured — add if missing)
  - Redirects to `/profile` on success
  - Re-renders `register.html` with an `error` message on failure (duplicate email, weak password, etc.), preserving the submitted `name`/`email` in the form

## Files to create
None.

## New dependencies
No new dependencies. Uses `flask.session`/`flask.request`/`flask.redirect` (already available via Flask) and `werkzeug.security.generate_password_hash` (already used in `database/db.py`).

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Keep all route logic in `app.py` (no blueprints)
- Set `app.secret_key` (e.g. from an env var with a dev fallback) so `session` works
- `/profile` still returns its Step 4 placeholder string — registration should redirect there but does not need to implement profile itself

## Definition of done
- [ ] Submitting `register.html` with valid, unique data creates a row in `users` with a hashed (not plaintext) password
- [ ] After successful registration, the browser is redirected to `/profile` and a session cookie is set
- [ ] Submitting with an email that already exists re-renders `register.html` with an error and does not create a duplicate row
- [ ] Submitting with a missing field or a password under 8 characters re-renders `register.html` with an error and does not hit the database
- [ ] Restarting the app and re-submitting the same valid registration a second time is correctly rejected as a duplicate email
- [ ] `GET /register` still renders the form normally with no errors

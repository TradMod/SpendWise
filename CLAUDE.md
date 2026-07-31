# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"SpendWise" — a Flask expense-tracker web app built as a **step-by-step learning project**. Large parts of the codebase are intentionally unfinished scaffolding: route handlers exist but return placeholder strings like `"Logout — coming in Step 3"`, and `database/db.py` is a stub comment describing what to build, not a working module. When asked to implement a "step," check `app.py` and `database/db.py` first for comments indicating what that step covers before designing a new approach.

## Commands

Environment is managed with `uv` (venv already created at `.venv`, Python 3.13).

```bash
source .venv/bin/activate          # activate the venv
uv pip install -r requirements.txt # install/sync dependencies
python app.py                      # run the dev server (debug=True, http://localhost:5001)
pytest                             # run tests (pytest-flask is installed; no tests/ dir exists yet)
pytest path/to/test_file.py::test_name   # run a single test once tests exist
```

There is no build step, linter, or frontend tooling configured.

## Architecture

- **Single-file Flask app**: all routes live directly in `app.py` — there are no blueprints. Follow that pattern (don't introduce blueprints/factories) unless the user asks for one.
- **Database layer**: `database/db.py` is meant to hold three functions, per its header comment:
  - `get_db()` — SQLite connection with `row_factory` and foreign keys enabled
  - `init_db()` — creates tables with `CREATE TABLE IF NOT EXISTS`
  - `seed_db()` — inserts sample dev data
  The SQLite file (`expense_tracker.db`) is gitignored and created at runtime, not committed.
- **Templates**: Jinja2, all extending `templates/base.html`, which defines `title`, `head`, `content`, and `scripts` blocks and wires up the navbar/footer. Forms in `login.html`/`register.html` POST to `/login` and `/register` with fields `name`/`email`/`password` (register) and `email`/`password` (login) — matching route handlers for these POSTs don't exist yet in `app.py`.
- **Static assets**: `static/css/style.css` holds all styling (no CSS framework); `static/js/main.js` is currently empty.
- **Auth/session model**: not yet implemented — `/logout`, `/profile`, and the `/expenses/*` CRUD routes are placeholders awaiting later steps (session-based auth is implied by the login/register forms, but no session handling exists yet).

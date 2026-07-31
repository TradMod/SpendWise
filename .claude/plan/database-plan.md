# Database Setup — Implementation Plan

## Context

`database/db.py` is currently a 5-line comment stub and `app.py` has no database wiring — this is "Step 1" of the SpendWise teaching project per `.claude/specs/database-steup.md` and `CLAUDE.md`. All later steps (auth, profile, expense CRUD) depend on a working SQLite data layer, so this step replaces the stub with real `get_db()` / `init_db()` / `seed_db()` functions and wires startup calls into `app.py`. No other file needs to change — no routes, no templates, no new dependencies (werkzeug 3.1.6 already provides `generate_password_hash`).

## Files to change

### 1. `database/db.py` (full replacement)

```python
import os
import sqlite3
from werkzeug.security import generate_password_hash

DB_PATH = os.path.join(os.path.dirname(os.path.dirname(os.path.abspath(__file__))), "expense_tracker.db")


def get_db():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys = ON")
    return conn


def init_db():
    conn = get_db()
    conn.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT UNIQUE NOT NULL,
            password_hash TEXT NOT NULL,
            created_at TEXT DEFAULT (datetime('now'))
        )
    """)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS expenses (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER NOT NULL,
            amount REAL NOT NULL,
            category TEXT NOT NULL,
            date TEXT NOT NULL,
            description TEXT,
            created_at TEXT DEFAULT (datetime('now')),
            FOREIGN KEY (user_id) REFERENCES users (id)
        )
    """)
    conn.commit()
    conn.close()


def seed_db():
    conn = get_db()
    existing = conn.execute("SELECT id FROM users LIMIT 1").fetchone()
    if existing is not None:
        conn.close()
        return

    password_hash = generate_password_hash("demo123")
    cursor = conn.execute(
        "INSERT INTO users (name, email, password_hash) VALUES (?, ?, ?)",
        ("Demo User", "demo@SpendWise.com", password_hash),
    )
    user_id = cursor.lastrowid

    sample_expenses = [
        (user_id, 45.50, "Food", "03-07-2026", "Groceries"),
        (user_id, 12.00, "Transport", "05-07-2026", "Bus pass"),
        (user_id, 89.99, "Bills", "07-07-2026", "Electricity bill"),
        (user_id, 25.00, "Health", "11-07-2026", "Pharmacy"),
        (user_id, 60.00, "Entertainment", "15-07-2026", "Movie night"),
        (user_id, 150.00, "Shopping", "20-07-2026", "New shoes"),
        (user_id, 10.00, "Other", "24-07-2026", "Miscellaneous"),
        (user_id, 33.20, "Food", "28-07-2026", "Restaurant"),
    ]
    conn.executemany(
        "INSERT INTO expenses (user_id, amount, category, date, description) VALUES (?, ?, ?, ?, ?)",
        sample_expenses,
    )
    conn.commit()
    conn.close()
```

Notes:
- `DB_PATH` resolves to the project root (`database/../expense_tracker.db`) regardless of cwd — matches the gitignored `expense_tracker.db` referenced in `CLAUDE.md`.
- `created_at TEXT DEFAULT (datetime('now'))` — SQLite requires parens around a function-call default.
- 8 seed expenses cover all 7 fixed categories (Food appears twice), dates as `DD-MM-YYYY` strings spread across July 2026 (today is 2026-07-31) — per spec, **not** ISO format.
- Every function opens its own connection via `get_db()` and closes it — no Flask `g`/`teardown_appcontext` wiring (out of scope for this step; `app.py` doesn't use `g` yet).
- `PRAGMA foreign_keys = ON` is per-connection in SQLite, so it must be (and is) re-applied on every `get_db()` call.
- `seed_db()` guards against duplicate seeding via a cheap `SELECT id FROM users LIMIT 1` existence check.

### 2. `app.py` (two small edits)

Add the import after the Flask import:
```python
from flask import Flask, render_template
from database.db import get_db, init_db, seed_db
```

Replace the bottom block:
```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)
```
with:
```python
if __name__ == "__main__":
    with app.app_context():
        init_db()
        seed_db()
    app.run(debug=True, port=5001)
```

Placing the app-context block inside `if __name__ == "__main__":` (rather than at module level) means DB setup runs only when `python app.py` is executed directly, not on every import — avoids side effects if a `tests/` dir imports `app` in a later step. No route handlers change in this step.

## Verification

1. Confirm `expense_tracker.db` is gitignored (it is, per `.gitignore`), then run `python app.py` from a clean state — server should start with no traceback.
2. `sqlite3 expense_tracker.db ".schema users"` / `".schema expenses"` — confirm columns/constraints match the spec exactly.
3. `sqlite3 expense_tracker.db "SELECT email, password_hash FROM users;"` — one row, `demo@SpendWise.com`, hash is not plaintext `demo123`.
4. `sqlite3 expense_tracker.db "SELECT category, date FROM expenses ORDER BY date;"` — 8 rows, all 7 categories present, dates in `DD-MM-YYYY` form within July 2026.
5. Stop/restart `python app.py` twice more — `SELECT COUNT(*) FROM users;` / `expenses` must stay at 1 / 8 (no duplicate seeding).
6. In the `sqlite3` CLI (with `PRAGMA foreign_keys = ON;` set manually for that session): inserting a duplicate email should fail with a UNIQUE constraint error; inserting an expense with a bogus `user_id` should fail with a FOREIGN KEY constraint error.
7. Spot check existing routes (`/`, `/register`, `/login`, `/logout`, `/profile`) still respond as before — this step shouldn't change route behavior.

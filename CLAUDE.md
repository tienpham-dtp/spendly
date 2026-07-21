# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Spendly is a Flask expense tracker built as a **step-by-step learning exercise** (code comments reference "Step 1", "Step 3", etc.). Several pieces are intentionally unfinished scaffolding, not bugs — don't "fix" them by inventing implementations unless asked:

- `database/db.py` is empty, meant to hold `get_db()` / `init_db()` / `seed_db()` (SQLite).
- `/logout`, `/profile`, `/expenses/*` routes in `app.py` just return placeholder strings.
- `/register` and `/login` only handle `GET`; their form templates POST to the same URLs with no handler wired up yet.
- `static/js/main.js` is an empty stub.

## Commands

```bash
source venv/bin/activate
pip install -r requirements.txt
python3 app.py      # dev server on http://localhost:5001, debug=True
pytest               # pytest-flask is installed, but no tests/ dir exists yet
```

No build step or linter is configured.

## Architecture

Single-file Flask app (no blueprints); all routes in `app.py`. Templates extend a shared `base.html` layout; `style.css` is one global stylesheet with CSS custom-property design tokens (`--ink`, `--accent`, `--accent-2`, `--paper*`, `--border`, `--danger`, `--font-display`/`--font-body`, `--radius-*`) and breakpoints at `900px`/`600px`. No JS framework — vanilla JS only (IIFEs, `addEventListener`).

```
.
├── app.py                       # all Flask routes
├── requirements.txt
├── database/
│   ├── __init__.py
│   └── db.py                    # empty — SQLite layer (get_db/init_db/seed_db) TBD
├── static/
│   ├── css/style.css            # single global stylesheet, design tokens (see above)
│   └── js/main.js               # empty stub
└── templates/
    ├── base.html                # shared layout: navbar, <main>, and the FOOTER (footer links live here, not landing.html)
    │                             #   exposes {% block title/head/content/scripts %}
    ├── landing.html              # home page; overrides head/scripts for its own scoped <style>/JS (e.g. demo modal)
    │                             #   instead of touching style.css/base.html
    ├── register.html             # form POSTs to /register — no POST handler yet
    ├── login.html                # form POSTs to /login — no POST handler yet
    ├── terms.html
    └── privacy.html
```

## Routes

| Function | Route | Method | Status |
|---|---|---|---|
| `landing()` | `/` | GET | Implemented — renders `landing.html` |
| `register()` | `/register` | GET | Partial — renders form, no POST handler yet |
| `login()` | `/login` | GET | Partial — renders form, no POST handler yet |
| `terms()` | `/terms` | GET | Implemented — renders `terms.html` |
| `privacy()` | `/privacy` | GET | Implemented — renders `privacy.html` |
| `logout()` | `/logout` | GET | Placeholder — returns `"Logout — coming in Step 3"` |
| `profile()` | `/profile` | GET | Placeholder — returns `"Profile page — coming in Step 4"` |
| `add_expense()` | `/expenses/add` | GET | Placeholder — returns `"Add expense — coming in Step 7"` |
| `edit_expense(id)` | `/expenses/<int:id>/edit` | GET | Placeholder — returns `"Edit expense — coming in Step 8"` |
| `delete_expense(id)` | `/expenses/<int:id>/delete` | GET | Placeholder — returns `"Delete expense — coming in Step 9"` |

## Working conventions

- Keep edits scoped to the named file(s) only when asked — page-specific styles/scripts have deliberately been kept inline in that page's `{% block head/scripts %}` rather than added to shared `style.css`/`base.html` (see `landing.html` above).
- Use `url_for('<endpoint>')` for internal links, not hardcoded paths.

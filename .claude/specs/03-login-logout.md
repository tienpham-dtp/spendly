# Spec: Login and Logout

## Overview

Wire up session-based authentication: a working `POST /login` that verifies credentials and starts a session, and a working `/logout` that ends it. Right now `login()` in `app.py` only handles `GET`, and `logout()` is a placeholder string. Neither `app.py` nor any template does anything with Flask sessions today. This step introduces the concept of a "logged-in user" for the first time — every downstream feature (profile, expenses) depends on knowing who the current user is via `session['user_id']`.

## Depends on

- Step 01 — Database setup (`database/db.py` with `get_db()`, `users` table, `get_user_by_email()`).
- Step 02 — Registration (`POST /register` creates hashed-password users; redirects to `/login?registered=1`, which `login.html` already displays a success banner for).

## Routes

- `POST /login` — validate email/password against `users`, start a session on success, redirect to `/profile` — public
- `GET /login` — unchanged, still renders the form — public
- `GET /logout` — clear the session, redirect to `/login` — logged-in (safe to call while logged out too; just no-ops and redirects)

No other new routes. `/profile` itself stays a placeholder string (Step 4 per CLAUDE.md) but must now be gated behind login — reachable only when `session['user_id']` is set, otherwise redirect to `/login`.

## Database changes

No database changes. The `users` table already has everything needed (`email`, `password_hash`). `get_user_by_email()` already exists in `database/db.py` and returns a row with `password_hash`.

## Templates

- **Create:** none
- **Modify:**
  - `templates/login.html` — no structural change needed; form already POSTs `email`/`password` to `/login` and already renders `error`/`registered` banners
  - `templates/base.html` — navbar currently hardcodes "Sign in" / "Get started" links; make it conditional — when a session is active, show the user's name and a "Sign out" link (`{{ url_for('logout') }}`) instead

## Files to change

- `app.py`:
  - Set `app.secret_key` (required for Flask sessions) — read from an environment variable with a fallback for local dev
  - Add `POST` handling to `login()`: look up user by email via `get_user_by_email()`, verify password with `werkzeug.security.check_password_hash`, on success set `session['user_id']` and redirect to `/profile`, on failure re-render `login.html` with a generic error (do not reveal whether the email exists)
  - Implement `logout()`: `session.clear()` (or pop `user_id`), redirect to `/login`
  - Add a way to gate `/profile` behind login (simple inline check redirecting to `/login` if `session.get('user_id')` is missing — a full `@login_required` decorator is optional, not required, at this stage)
  - `profile()` stays a placeholder string per CLAUDE.md, just now reachable only when logged in
- `templates/base.html` — conditional navbar based on session state

## Files to create

None.

## New dependencies

No new dependencies. `werkzeug.security` is already installed (used by registration for `generate_password_hash`); this step uses its `check_password_hash` counterpart.

## Rules for implementation

- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug — verify with `check_password_hash`, never compare `password_hash` directly
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Login error must be a single generic message (e.g. "Invalid email or password") for both "no such user" and "wrong password" — never reveal which one it was
- Do not implement "remember me" / persistent cookies, password reset, or rate limiting — out of scope for this step
- `session['user_id']` is the only piece of user state stored in the session for now

## Definition of done

- [ ] `GET /login` still renders the form with no errors
- [ ] Submitting the seeded demo user's credentials (`demo@spendly.com` / `demo123`) redirects to `/profile` and shows the placeholder profile string
- [ ] Submitting a correct email with a wrong password re-renders `login.html` with a generic "Invalid email or password" error and does not start a session
- [ ] Submitting an email that doesn't exist re-renders `login.html` with the same generic error (no distinction from wrong-password case)
- [ ] After logging in, the navbar shows a "Sign out" (or similar) link instead of "Sign in" / "Get started"
- [ ] Visiting `/profile` without being logged in redirects to `/login` instead of showing the placeholder
- [ ] Visiting `/logout` while logged in clears the session and redirects to `/login`; a subsequent visit to `/profile` redirects to `/login` again
- [ ] Visiting `/logout` while already logged out does not error — just redirects to `/login`
- [ ] No unhandled exceptions / 500s for any of the above cases — verified by exercising each path in the running app

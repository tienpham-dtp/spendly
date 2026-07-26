# Spec: Registration

## Overview

Wire up the `/register` route to actually create accounts. Right now `register()` in `app.py` only handles `GET` and renders `register.html`, whose form already POSTs to `/register` with `name`, `email`, and `password` fields — there's no handler for the POST yet. This step adds that handler: validate the submitted form, hash the password, insert a new row into `users` via `database/db.py`, and redirect the user into the app. On success, the suer is shown with a success message and then redirected to login page. This is the first step that turns the static auth pages into a working feature, and everything downstream (login, sessions, profile, expenses) depends on users actually being able to sign up.

## Depends on

- Step 01 — Database setup (`database/db.py` with `get_db()`, `init_db()`, `users` table with `id`, `name`, `email` (unique), `password_hash`, `created_at`).

## Routes

- `POST /register` - accept the registration form, validate input, create the user, redirect to `/login` - public
- `GET /register` - unchanged, still renders the empty form - public

No other new routes. Login/session handling (i.e. actually logging the new user in) is out of scope for this step — register only creates the account; the existing `/login` route remains a GET-only placeholder per CLAUDE.md.

## Database Changes

No database changes. The `users` table (from `01-database-setup.md`) already has everything needed: `name`, `email` (unique), `password_hash`. No new tables or columns.

## Templates

- Create: none
- Modify: `templates/register.html` — add a `confirm_password` input alongside `password` so the user types their intended password twice; re-populate `name`/`email` values on validation failure so the user doesn't retype everything (e.g. `value="{{ name or '' }}"`); passwords are never re-populated

## Files to change

- `app.py` — add `POST` handling to the `register()` view (validation, calling into `database/db.py`, flashing/passing `error`, redirecting on success); validation must include checking `password` matches `confirm_password`
- `database/db.py` — add a `create_user(name, email, password)` (or equivalent) helper function used by the route
- `templates/register.html` — add `confirm_password` field; repopulate submitted `name`/`email` values on error

## Files to create

None.

## New dependencies

No new dependencies.

## Rules for implementation

- No SQLAlchemy or ORMs
- Parameterised queries only
- Password hashed with werkzeug (`generate_password_hash`)
- Use CSS variables — never hardcode hex values
- All templates extend base.html
- Duplicate email must be caught and shown as a friendly `error` in the template, not a raw `IntegrityError` / 500
- Basic server-side validation required for all fields (non-empty name, plausible email format, minimum password length, `password` matches `confirm_password`) even though the HTML form has `required` — never trust client-side validation alone
- Do not implement session/login logic in this step — after successful registration, redirect to `/login` with a flash/success message rather than creating a session

## Definition of done

- [ ] `GET /register` still renders the empty form with no errors
- [ ] Submitting valid name/email/password creates a new row in `users` with a hashed (not plaintext) password
- [ ] Submitting with an email that already exists re-renders `register.html` with a clear error and does not create a duplicate row
- [ ] Submitting with an empty name, invalid email format, or too-short password re-renders `register.html` with a clear error and does not hit the database
- [ ] Submitting with a `password` and `confirm_password` that don't match re-renders `register.html` with a clear error and does not create a row
- [ ] On success, the browser is redirected to `/login`
- [ ] No unhandled exceptions / 500s for any of the above cases — verified by exercising each path in the running app

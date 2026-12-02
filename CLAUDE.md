# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly is a personal expense tracker built with Flask, server-rendered Jinja templates, SQLite, and plain CSS and JavaScript. Amounts are in rupees (₹).

## Commands

Run these from the repo root in PowerShell. The virtualenv is in `venv/`.

```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

python app.py                      # dev server with debug mode at http://localhost:5001

python -m pytest                               # all tests
python -m pytest tests/test_file.py            # one file
python -m pytest tests/test_file.py::test_name # one test
```

There are no tests yet, and no `tests/` directory, `conftest.py`, or pytest config; the paths above are examples. `pytest` and `pytest-flask` are installed. `pytest-flask` fixtures such as `client` require you to define an `app` fixture. Use `python -m pytest` rather than `pytest` so that the repo root is on the import path.

No linter, formatter, or build step is configured.

## Step-by-step scaffold

This is a teaching codebase that students build out in numbered steps. Unimplemented parts are intentional: implement only the step or feature that was asked for, and leave other stubs alone.

- `database/db.py` contains only comments (Step 1). It is meant to provide:
  - `get_db()`: a SQLite connection with `row_factory` set and foreign keys enabled
  - `init_db()`: creates all tables using `CREATE TABLE IF NOT EXISTS`
  - `seed_db()`: inserts sample development data
- The placeholder routes in `app.py` return plain strings that name their step: logout (3), profile (4), and adding, editing, and deleting expenses (7, 8, 9).
- The login and register forms send `POST` to `/login` and `/register`, but those routes currently accept only `GET`. Both templates already display an `error` variable if one is passed in.

No schema exists yet, and nothing imports `database/`. `.gitignore` expects the database file to be named `expense_tracker.db`.

## Frontend

- All routes are defined directly on the app in `app.py` (no blueprints).
- Page templates extend `templates/base.html`, which provides the navbar and footer and the `title`, `head`, `content`, and `scripts` blocks. The navbar always shows the signed-out links; it has no logged-in state yet.
- All styles are in `static/css/style.css`, divided into sections by banner comments, with the responsive rules at the end. Use the color, font, radius, and width variables defined in `:root`.
- The CSS reset removes all margins and padding, including browser defaults such as `<dialog>` centering, so new elements need their spacing set explicitly.
- `static/js/main.js` is loaded on every page and is still empty. Script specific to one page goes in its `scripts` block, as the video modal in `landing.html` does. That modal creates the YouTube iframe only when opened and removes it on close, so nothing loads from YouTube before a click and playback stops on close.
- No JavaScript framework or CSS library is used.

## Legal pages

`templates/privacy.html` and `templates/terms.html` describe what the app collects, how it uses that data, and which third-party services it uses. When a change affects any of these, check both pages and update their "Last updated" dates if you edit them.

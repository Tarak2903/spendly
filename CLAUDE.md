# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Spendly" — a Flask + SQLite expense tracker built as a step-by-step teaching scaffold. Much of it is intentionally unimplemented; placeholder routes and stubs are labeled with the step number that will implement them.

## Commands

```bash
python -m venv venv && venv\Scripts\activate   # Windows (venv/ is gitignored)
pip install -r requirements.txt
python app.py                                   # dev server, debug mode, http://localhost:5001
pytest                                          # tests (pytest + pytest-flask; no tests exist yet)
pytest path/to/test_file.py::test_name          # single test
```

## Architecture

- `app.py` — single Flask app with all routes. Only `/`, `/register`, `/login` render templates (GET only, no form handling yet). `/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete` are string-returning placeholders ("coming in Step N") to be replaced in order.
- `database/db.py` — currently comment-only stub. Per its header, it must provide `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS`), and `seed_db()` (dev sample data). The DB file `expense_tracker.db` is gitignored.
- `templates/` — Jinja templates extending `base.html` (navbar, footer, `title`/`head`/`content` blocks). Links use `url_for('<endpoint>')`, so endpoint names in `app.py` (e.g. `landing`, `login`, `register`) must stay stable.
- `static/css/style.css` (single stylesheet, Google Fonts DM Serif Display/DM Sans loaded in `base.html`) and `static/js/main.js` (currently empty).

## Notes

- Port is 5001 (not Flask's default 5000).
- No secret key is configured yet; add one before using `session` for login (Step 3).

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A small Flask app with server-rendered Jinja2 templates: a course list (`/`), course detail pages (`/course/<int:course_id>`), and a contact form (`/contact`). There is no database, JavaScript build, or linter.

## Commands

Activate the virtual environment first; Flask is installed there, not in the system Python.

```bash
# Setup
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run (debug mode, http://127.0.0.1:5000)
python src/app.py

# Run all tests
python -m unittest discover -s tests

# Run a single test
python -m unittest tests.test_app.AppTestCase.test_index
```

Run these from the project root.

## Architecture

- **Imports are relative to `src/`, which is not a package.** Modules use `from views import ...` and `from models import ...`, not `from src.views`. This works because `python src/app.py` puts `src/` on the path; `tests/test_app.py` inserts it into `sys.path` manually, and any new test file must do the same.
- **Adding a page touches three places:** a plain function in `src/views.py`, an import plus `app.add_url_rule()` call in `src/app.py` (no `@app.route` decorators), and a template extending `layout.html`. Nav links live in `layout.html`.
- **Course IDs are 1-based positions in the `courses` list** in `src/models.py`; `Course` has no ID field. `index.html` builds links with `loop.index`, and the `course` view looks up `courses[course_id - 1]`. Append new courses to the end: inserting or reordering changes existing URLs, and tests rely on specific IDs. Out-of-range IDs return 404 from the view; non-integer IDs return 404 from the `<int:course_id>` route converter.
- **The contact form is validated on the server** in the `contact` view. Failures re-render `contact.html` with an `errors` dict and the submitted values, with status 200. Successful submissions are only printed to stdout, not stored or sent.

### Styling

All CSS is in `src/static/css/styles.css`. Design tokens are CSS variables in its `:root` block, and the full design system is in `.claude/skills/ui-designer/references/design-system.md`. Newer home page styles use the variables; header and contact page styles still hardcode older colors. `.container`, `h1`, and the header are each styled twice in the file, so check for later overrides when changing them.

## Development Workflow

### Add Unit Tests

- Whenever you add any changes add unit tests and run and make sure the tests passes.

### Verify Changes with Playwright (MANDATORY)

**After implementing any new feature, you MUST:**

1. Start the Flask application (if not already running - `python src/app.py`)
2. Use the Playwright MCP tool to connect to the application at `http://127.0.0.1:5000`
3. Navigate to and interact with the new feature to verify it works correctly
4. Take a screenshot of the working feature
5. Save the screenshot in the `test-output/` folder with a descriptive filename (e.g., `feature-name-verification-YYYY-MM-DD.png`)

This step ensures that all features are visually verified and provides documentation of the working state of the application.

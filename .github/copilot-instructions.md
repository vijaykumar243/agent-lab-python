---
name: workspace-instructions
description: Shared workspace guidance for AI coding agents working on the Soc Ops FastAPI + HTMX application.
---

## Development checklist
- [ ] `uv run ruff check .` (lint)
- [ ] `uv sync` (build/dependencies)
- [ ] `uv run pytest` (test)

This is a FastAPI + Jinja2 + HTMX social bingo app.

Key commands:
- `uv sync`
- `uv run pytest`
- `uv run ruff check .`
- `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`

Project conventions:
- Python 3.13+ with `uv`.
- `app/main.py`: routes and templates.
- `app/game_service.py`: session game state.
- `app/game_logic.py`: board generation and bingo logic.
- `app/models.py`: domain models.
- `app/data.py`: questions and free-space.
- Templates: `app/templates/`, partials in `app/templates/components/`.
- Static assets: `app/static/`.

Testing:
- Run `uv run pytest` after changes.
- Prefer focused tests in `tests/test_game_logic.py` and `tests/test_api.py`.

Frontend:
- Use Jinja2/CSS and HTMX partials.
- Avoid custom client-side JavaScript.
- See `.github/instructions/frontend-design.instructions.md`.
- Do not use VS Code Simple Browser.

Design guide:
- Commit to a strong theme for each redesign.
- Use CSS variables, glassmorphism, gradients, and layered depth for polish.
- Prefer distinctive typography, bold accent colors, and visible motion over generic UI styling.
- Keep UI changes within templates and `app/static/css/app.css` unless new assets are required.

Notes:
- Session state is in-memory and cookie-keyed.
- Reference `workshop/` and `docs/` for context without copying them.
- Prioritize `app/` files for behavior, routing, and templates.

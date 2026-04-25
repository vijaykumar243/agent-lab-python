🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

**A playful social bingo experience for teams, meetups, and event icebreakers.**

Create a fun, collaborative game in seconds with a responsive bingo board, randomized prompts, and modern Python web tech.

## Why Soc Ops?

- 🎉 Turn a simple meeting into an interactive icebreaker.
- 📱 Use a polished mobile-friendly board for live events.
- 🧠 Spark conversation with randomized social prompts.
- 🧩 Learn FastAPI, Jinja2, and HTMX through a real-world app.

## What makes it special?

- **Instant game play** with no login required.
- **Dynamic board generation** so every session feels fresh.
- **Session-backed state** keeps each player's board consistent.
- **HTMX-powered interactivity** for smooth page updates without client-side JavaScript.

## Try it locally

```bash
cd /workspaces/agent-lab-python
uv sync
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Open `http://127.0.0.1:8000` and start your game.

## Explore the workshop

This repo includes a guided lab that walks through the app step-by-step:

| Part | What you’ll build |
|------|-------------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Project overview and setup |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Environment and context engineering |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | UI design and frontend structure |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Question engine and game logic |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Advanced multi-agent workflow |

> 📘 Offline workshop content is also available in the `workshop/` folder.

## Core files to explore

- `app/main.py` — route definitions, templates, and session handling
- `app/game_logic.py` — bingo board generation and win detection
- `app/game_service.py` — in-memory game state per session
- `app/models.py` — domain models for cards and moves
- `app/templates/` — UI structure, board layouts, and reusable components

## Ready to build on it?

Use `Soc Ops` as a launchpad for:

- custom event bingo themes
- team-building activities
- classroom warmups
- workshop demos and interactive learning experiences

---

Built with Python, FastAPI, Jinja2, and HTMX.

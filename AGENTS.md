# AGENTS.md

## Development Checklist (mandatory before every commit)

1. `uv run ruff check .` - no lint errors
2. `uv sync` - dependencies resolve cleanly
3. `uv run pytest` - all tests pass
4. No unused imports or variables; snake_case + type hints throughout

## Project

**Soc Ops** - Social Bingo game built with FastAPI + Jinja2 + HTMX. No JS frameworks.

```
app/
  main.py         # Routes & HTMX endpoints
  models.py       # Pydantic models (GameState, BingoSquareData, BingoLine)
  game_logic.py   # Pure functions: board gen, toggle, bingo detection
  game_service.py # GameSession - server-side state via signed cookies
  data.py         # 24 icebreaker prompts
  templates/      # Jinja2: base.html, home.html, components/ (HTMX partials)
  static/         # Custom CSS utilities & vendored htmx.min.js
tests/            # pytest: test_api.py (TestClient), test_game_logic.py (unit)
```

## Key Rules

- HTMX only - no client-side JS frameworks
- `game_logic.py` stays pure (no I/O, no side effects)
- Custom Tailwind-like CSS in `app/static/css/app.css` - do not add CSS frameworks
- Styling reference: [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)

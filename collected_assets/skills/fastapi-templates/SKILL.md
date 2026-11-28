---
name: fastapi-templates
description: Design, build, and test production Python FastAPI services using async patterns, Pydantic v2 validation, dependency injection, structured error handling, and layered architecture. Use when creating or refactoring FastAPI APIs and microservices; use api-design-skill for transport contract design and nodejs-backend-skill for Node.js backends.
---

# FastAPI Templates

Build clean, async-ready Python FastAPI backends with explicit boundaries across routers, dependencies, services, and persistence.

## Inspect First

Before creating or editing FastAPI code, inspect:

- `pyproject.toml` / `requirements.txt` / `uv.lock`, Python version, and installed `fastapi`, `pydantic`, `sqlalchemy`, and `alembic` versions
- Existing directory layout (`app/api/`, `app/core/`, `app/models/`, `app/schemas/`, `app/services/`)
- Test runner and async client setup (`pytest`, `pytest-asyncio`, `httpx.AsyncClient`)

## Core Principles & Workflow

1. **Layered Separation:** Keep FastAPI `APIRouter` handlers thin—validate inputs/outputs with Pydantic v2 schemas (`model_config = ConfigDict(from_attributes=True)`), inject dependencies via `Depends` / `Annotated`, and place business logic in service modules.
2. **Respect Async vs. Sync Execution:** Use `async def` only with genuinely non-blocking async I/O (`asyncpg`, `httpx.AsyncClient`). Use standard `def` (or run in a threadpool) for blocking CPU/sync-library calls so the event loop is never stalled.
3. **Lifespan Over Deprecated Events:** Manage startup/shutdown resources (DB engines, HTTP connection pools, ML models) using `@asynccontextmanager async def lifespan(app: FastAPI)` rather than deprecated `@app.on_event`.
4. **Typed Configuration & Structured Errors:** Load settings via `pydantic_settings.BaseSettings`, register centralized exception handlers that never leak stack traces in production, and attach explicit `response_model` and status codes to routes.
5. **Async Tests With Isolated Fixtures:** Test routes with `httpx.AsyncClient(transport=ASGITransport(app=app), ...)` and override DB/auth dependencies cleanly per test.

See [async-architecture-patterns.md](references/async-architecture-patterns.md) for a production project layout, lifespan setup, dependency injection, and pytest fixture template.

## Verification Checklist

- [ ] `pytest` passes against async routes, validation errors (422), auth guards (401/403), and service error paths
- [ ] Static checks pass (`ruff check`, `mypy` or `pyright` if configured)
- [ ] No blocking sync HTTP/DB calls inside `async def` endpoints
- [ ] Secrets and DB URLs loaded via environment/`BaseSettings`, never hardcoded

## Reference

Adapted for this repository's standards with reference to official FastAPI guidance and `wshobson/fastapi-templates`.

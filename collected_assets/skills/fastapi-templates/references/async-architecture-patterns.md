# FastAPI Async Architecture Reference

## 1. Recommended Project Layout

```text
app/
├── main.py              # FastAPI app, lifespan, middleware, exception handlers
├── core/
│   ├── config.py        # BaseSettings
│   └── security.py      # Auth/token verification
├── api/
│   ├── deps.py          # Shared Depends / Annotated aliases
│   └── v1/routes/       # Thin APIRouter modules
├── schemas/             # Pydantic v2 request/response models
├── models/              # ORM models (e.g. SQLAlchemy 2.0)
└── services/            # Domain/business logic
```

## 2. Lifespan & Annotated Dependency Injection

```python
from contextlib import asynccontextmanager
from typing import Annotated
from fastapi import Depends, FastAPI
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=15.0)
    try:
        yield
    finally:
        await app.state.http.aclose()

app = FastAPI(title="Service API", lifespan=lifespan)

async def get_db() -> AsyncIterator[AsyncSession]:
    async with async_session_maker() as session:
        yield session

DbSession = Annotated[AsyncSession, Depends(get_db)]
```

## 3. Testing Pattern (`httpx.AsyncClient` + `ASGITransport`)

```python
import pytest
from httpx import ASGITransport, AsyncClient

@pytest.mark.anyio
async def test_health_check():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        resp = await client.get("/health")
    assert resp.status_code == 200
```

# Quality Guidelines

> Code quality standards for backend development.

---

## Overview

This project enforces strict code quality standards using automated tools. All code must pass linting, type checking, and test coverage requirements before submission.

---

## Technology Stack

| Category | Tool | Purpose |
|----------|------|---------|
| Package Manager | **UV** (recommended) or Poetry | Dependency management |
| Linter/Formatter | **Ruff** | Replaces Black + Flake8 + isort |
| Type Checker | **Pyright** or `mypy --strict` | Static type analysis |
| Testing | **pytest** + pytest-asyncio + httpx | Unit/integration tests |
| Pre-commit | **pre-commit** | Automated checks before commit |

---

## Required Patterns

### Type Annotations

All functions and classes **must** have type hints. No `Any` types allowed.

```python
# Good
def get_user_by_id(user_id: int) -> User | None:
    ...

# Bad
def get_user_by_id(user_id):
    ...
```

### Dependency Injection

Use `Annotated` + `Depends` for FastAPI dependency injection:

```python
from fastapi import Depends
from typing import Annotated

async def get_current_user(
    session: Annotated[AsyncSession, Depends(get_session)],
    token: Annotated[str, Depends(oauth2_scheme)]
) -> User:
    ...
```

### Async Patterns

Always use async/await for I/O operations:

```python
# Good
async def get_users(session: AsyncSession) -> list[User]:
    result = await session.execute(select(User))
    return list(result.scalars().all())

# Bad (synchronous)
def get_users(session: AsyncSession) -> list[User]:
    result = session.execute(select(User))  # No await
    return list(result.scalars().all())
```

---

## Forbidden Patterns

### Never Use

| Pattern | Why Forbidden |
|---------|---------------|
| `Any` type hint | Defeats type safety |
| Synchronous DB drivers | Blocks async event loop |
| `print()` for logging | Not structured, not configurable |
| Bare `except:` | Catches too much, hides bugs |
| Global mutable state | Creates race conditions |
| String-based SQL | SQL injection risk (use ORM) |
| Hardcoded secrets | Security vulnerability |

---

## Testing Requirements

### Coverage

- Minimum **85%** code coverage
- Every API endpoint must have:
  - Happy path test
  - Error path test

### Test Structure

```python
# tests/api/test_users.py
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.fixture
async def client():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac

@pytest.mark.asyncio
async def test_get_user_success(client: AsyncClient, db_session):
    response = await client.get("/api/v1/users/1")
    assert response.status_code == 200
    assert response.json()["email"] == "test@example.com"

@pytest.mark.asyncio
async def test_get_user_not_found(client: AsyncClient):
    response = await client.get("/api/v1/users/999")
    assert response.status_code == 404
```

### Test Fixtures

```python
# tests/conftest.py
import pytest
import asyncio
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlmodel import SQLModel

@pytest.fixture(scope="session")
def event_loop():
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
async def db_session():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)

    async_session = async_sessionmaker(engine, expire_on_commit=False)
    async with async_session() as session:
        yield session

    await engine.dispose()
```

---

## Code Review Checklist

### Before Submitting

- [ ] Code passes `ruff format`
- [ ] Code passes `ruff check --select I,E,F`
- [ ] Code passes `pyright` (no errors)
- [ ] Tests pass: `pytest`
- [ ] Coverage ≥ 85%: `pytest --cov`
- [ ] No hardcoded secrets
- [ ] All functions have type hints
- [ ] Pre-commit hooks pass: `pre-commit run --all-files`

### When Reviewing

- [ ] Logic is correct and complete
- [ ] Error handling is proper
- [ ] Type hints are accurate
- [ ] No security vulnerabilities
- [ ] Tests are meaningful
- [ ] API responses are documented in OpenAPI
- [ ] Logs include appropriate context

---

## Pre-commit Configuration

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: ruff-format
        name: ruff format
        entry: ruff format
        language: system
        types: [python]

      - id: ruff-check
        name: ruff check
        entry: ruff check --select I,E,F --fix
        language: system
        types: [python]

      - id: pyright
        name: pyright
        entry: pyright
        language: system
        types: [python]
        pass_filenames: false

      - id: pytest
        name: pytest
        entry: pytest --cov --cov-fail-under=85
        language: system
        pass_filenames: false
```

---

## Common Mistakes

### Code Quality

- **Not running tools before commit**: Always run `pre-commit run --all-files`
- **Weak type hints**: Don't use `Optional[X]` - use `X | None`
- **Missing error tests**: Every endpoint needs error case coverage
- **Flaky tests**: Don't depend on external services, use mocks/fixtures

### Performance

- **N+1 queries**: Use `selectinload()` for relationships
- **Blocking calls**: Never use sync DB in async context
- **No indexes**: Add `index=True` on frequently queried columns

### Security

- **No input validation**: Always validate with Pydantic schemas
- **Exposing internals**: Return only necessary fields
- **Logging secrets**: Never log passwords, tokens, or keys

# Directory Structure

> How backend code is organized in this project.

---

## Overview

This project uses a `src/` layout to align with frontend conventions and enable large project scaling. All business logic lives under `src/app/`.

### Technology Stack

- **Framework**: FastAPI (Python 3.12+)
- **Project Manager**: UV (recommended) or Poetry
- **Structure**: `src/` layout

---

## Directory Layout

```
.
├── pyproject.toml              # UV / Poetry / Hatch configuration
├── alembic.ini                 # Alembic migration configuration
├── alembic/                    # Database migrations
│   └── versions/              # Migration scripts
├── src/
│   ├── app/                    # Main application package
│   │   ├── main.py             # FastAPI instance + lifespan
│   │   ├── __init__.py
│   │   ├── core/               # Core configuration
│   │   │   ├── __init__.py
│   │   │   ├── config.py       # Settings (Pydantic BaseSettings)
│   │   │   ├── db.py           # engine + session + get_session
│   │   │   ├── security.py     # JWT / OAuth2 utilities
│   │   │   └── logging.py      # structlog + loguru configuration
│   │   ├── api/                # API routes
│   │   │   ├── __init__.py
│   │   │   ├── v1/             # Versioned API routes
│   │   │   │   ├── __init__.py
│   │   │   │   ├── auth.py     # Authentication endpoints
│   │   │   │   ├── users.py    # User management
│   │   │   │   └── items.py    # Item management
│   │   │   ├── deps.py         # Global dependencies (current_user, etc.)
│   │   │   └── router.py       # Main API router
│   │   ├── models/             # SQLModel database models
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   └── item.py
│   │   ├── schemas/            # Pydantic request/response schemas
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   └── item.py
│   │   ├── crud/               # CRUD operations (Repository pattern)
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   └── item.py
│   │   ├── services/           # Complex business logic
│   │   │   ├── __init__.py
│   │   │   └── auth.py
│   │   ├── utils/              # Utility functions
│   │   │   ├── __init__.py
│   │   │   └── helpers.py
│   │   └── exceptions.py      # Custom exceptions
│   ├── tests/                  # Test package
│   │   ├── __init__.py
│   │   ├── conftest.py         # Pytest fixtures
│   │   └── api/                # API tests
│   └── types/                  # Shared types (OpenAPI generated)
│       └── __init__.py
├── .env.example                # Environment variable template
├── docker-compose.yml          # Development services (postgres + redis + app)
├── Dockerfile
└── README.md
```

---

## Module Organization

### Rules

1. **All business code must live under `src/app/`**
2. **API routes are organized by feature** (auth, users, items)
3. **Models and schemas are separated** - models for DB, schemas for validation
4. **CRUD operations use Repository pattern** in `crud/` directory
5. **Complex business logic goes in `services/`**
6. **Simple utilities go in `utils/`**

### Feature-Based Structure (Optional for Large Projects)

For large applications, further split by domain:

```
src/app/
├── features/
│   ├── users/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── crud/
│   │   ├── services/
│   │   └── api/
│   └── items/
│       └── ...
└── core/
```

Keep it simple first - only add domain splitting when needed.

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Python packages | `snake_case` | `user_accounts` |
| Python modules | `snake_case` | `auth_handler.py` |
| Classes | `PascalCase` | `UserService` |
| Functions | `snake_case` | `get_user_by_email` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Environment variables | `UPPER_SNAKE_CASE` | `DATABASE_URL` |

---

## Examples

### Main Application Entry Point

```python
# src/app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    logger.info("Application starting up")
    yield
    # Shutdown
    logger.info("Application shutting down")

app = FastAPI(title="My API", lifespan=lifespan)
```

### API Router

```python
# src/app/api/v1/users.py
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/{user_id}")
async def get_user(user_id: int, session: AsyncSession = Depends(get_session)):
    ...
```

# Backend Development Guidelines

> Best practices for backend development in this project.

---

## Overview

This project follows **Python 3.12+** with **FastAPI** for backend development, designed to integrate seamlessly with **Next.js 16** frontend using **Vibe Coding** patterns.

---

## Guidelines Index

| Guide | Description | Status |
|-------|-------------|--------|
| [Directory Structure](./directory-structure.md) | Module organization and file layout | ✅ Filled |
| [Database Guidelines](./database-guidelines.md) | ORM patterns, queries, migrations | ✅ Filled |
| [Error Handling](./error-handling.md) | Error types, handling strategies | ✅ Filled |
| [Quality Guidelines](./quality-guidelines.md) | Code standards, linting, testing | ✅ Filled |
| [Logging Guidelines](./logging-guidelines.md) | Structured logging, log levels | ✅ Filled |

---

## Quick Start

### Project Initialization

```bash
# 1. Create project
uv init my-backend --app
cd my-backend

# 2. Add core dependencies
uv add fastapi[standard] sqlmodel alembic python-jose[cryptography] passlib[bcrypt] structlog loguru python-dotenv pydantic-settings httpx

# 3. Add dev dependencies
uv add --dev ruff pyright pytest pytest-asyncio pytest-cov pre-commit

# 4. Initialize alembic
alembic init -t async alembic
```

---

## Core Principles

1. **Type Safety First**: All code must have type hints, no `Any`
2. **Async Everything**: Use `async`/`await` for all I/O operations
3. **SQLModel for Data**: Models are both Pydantic schemas and SQLAlchemy models
4. **Structured Error Handling**: Unified exception hierarchy with consistent JSON responses
5. **Structured Logging**: JSON logs in production, colored output in development
6. **85%+ Test Coverage**: Every endpoint needs happy path and error path tests

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.12+ |
| Framework | FastAPI |
| ORM | SQLModel 0.0.22+ |
| Migrations | Alembic |
| Database | PostgreSQL 16+ (prod), SQLite (dev) |
| Auth | JWT (python-jose), bcrypt (passlib) |
| Logging | structlog + loguru |
| Linting | Ruff |
| Type Check | Pyright |
| Testing | pytest + pytest-asyncio |
| Package Manager | UV |

---

## File Structure

```
src/
├── app/
│   ├── main.py           # FastAPI instance + lifespan
│   ├── core/             # Config, DB, Security, Logging
│   ├── api/              # Route handlers (v1/)
│   ├── models/            # SQLModel models
│   ├── schemas/           # Pydantic schemas
│   ├── crud/             # Repository pattern
│   ├── services/          # Business logic
│   └── exceptions.py      # Custom exceptions
├── tests/                 # pytest tests
└── types/                 # Shared types
```

---

## Key Conventions

### Database
- Use `async_sessionmaker` + `create_async_engine`
- All models inherit `SQLModel`
- Separate table models (`models/`) from schemas (`schemas/`)
- Use `Field(index=True)` for frequently queried columns
- Soft delete with `is_deleted` + `deleted_at`

### API
- Version routes: `/api/v1/`
- All responses documented in OpenAPI
- Consistent error format: `{"detail", "code", "status_code"}`
- Use `Depends` for dependency injection

### Code Quality
- `ruff format` + `ruff check --select I,E,F`
- `pyright --strict`
- ≥85% test coverage
- Pre-commit hooks required

---

**Language**: All documentation should be written in **English**.

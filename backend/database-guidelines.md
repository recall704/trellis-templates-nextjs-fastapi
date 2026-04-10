# Database Guidelines

> Database patterns and conventions for this project.

---

## Overview

This project uses **Python 3.12+** with **FastAPI** and follows async-first patterns. All database operations must be asynchronous.

### Technology Stack

- **Production Database**: PostgreSQL 16+ (via `asyncpg` driver)
- **Development/Test Database**: SQLite (`file: ./dev.db`) or PostgreSQL (via `docker-compose`)
- **ORM**: SQLModel 0.0.22+ (Pydantic v2 + SQLAlchemy 2.0)
- **Migrations**: Alembic

---

## Query Patterns

### SQLModel Setup

All models inherit from `SQLModel`. Use `create_async_engine` + `async_sessionmaker`:

```python
from sqlmodel import create_engine, async_session
from sqlalchemy.ext.asyncio import create_async_engine

# Connection string examples:
# PostgreSQL: "postgresql+asyncpg://user:pass@localhost/dbname"
# SQLite: "sqlite+aiosqlite:///./dev.db"

engine = create_async_engine(DATABASE_URL, echo=False)
async_session_maker = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_maker() as session:
        yield session
```

### Model Structure

```python
from sqlmodel import SQLModel, Field, Relationship
from datetime import datetime

class BaseModel(SQLModel):
    """Base model with common fields for all table models"""
    id: int | None = Field(default=None, primary_key=True)
    created_at: datetime = Field(default_factory=lambda: datetime.utcnow(), index=True)
    updated_at: datetime = Field(default_factory=lambda: datetime.utcnow())

class SoftDeleteMixin:
    """Optional mixin for soft delete support"""
    is_deleted: bool = Field(default=False, index=True)
    deleted_at: datetime | None = Field(default=None)
```

### Schema Separation

- **Table Models**: Define in `models/` - represent database tables
- **Pydantic Schemas**: Define in `schemas/` - for request/response validation
- **Relationship Usage**: Use `relationship()` for FK associations

```python
# models/user.py
class User(BaseModel, SoftDeleteMixin, table=True):
    __tablename__ = "users"

    email: str = Field(unique=True, index=True)
    hashed_password: str
    full_name: str | None = None
    items: list["Item"] = Relationship(back_populates="owner")

# schemas/user.py
class UserRead(SQLModel):
    id: int
    email: str
    full_name: str | None

class UserCreate(SQLModel):
    email: str
    password: str
    full_name: str | None = None
```

### CRUD Operations

Use Repository pattern in `crud/` directory:

```python
# crud/user.py
async def create_user(session: AsyncSession, user_in: UserCreate) -> User:
    hashed_password = hash_password(user_in.password)
    db_user = User(email=user_in.email, hashed_password=hashed_password)
    session.add(db_user)
    await session.commit()
    await session.refresh(db_user)
    return db_user

async def get_user_by_email(session: AsyncSession, email: str) -> User | None:
    result = await session.execute(
        select(User).where(User.email == email, User.is_deleted == False)
    )
    return result.scalar_one_or_none()
```

---

## Migrations

### Alembic Configuration

```bash
# Initialize alembic with async support
alembic init -t async alembic

# Create migration
alembic revision --autogenerate -m "add users table"

# Apply migrations
alembic upgrade head
```

### Migration Guidelines

- Store migrations in `alembic/versions/`
- Always use `autogenerate` when possible
- Manually review generated migrations before applying
- Never modify existing migration files

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Table names | snake_case, plural | `user_accounts` |
| Column names | snake_case | `created_at`, `is_deleted` |
| Index names | `ix_<table>_<column>` | `ix_users_email` |
| Foreign keys | `<table>_id` | `owner_id` |

---

## Common Mistakes

### DO NOT

- Use synchronous database drivers (blocks async event loop)
- Query inside loops (use batch operations)
- Forget to `await` session operations
- Use `expire_on_commit=False` without understanding implications
- Hardcode connection strings (use environment variables)

### DO

- Always use `async`/`await` for database operations
- Use `commit()` or `flush()` to persist changes
- Close sessions properly (use `async with` context managers)
- Use `index=True` for frequently queried columns
- Add `deleted_at` timestamp for soft deletes instead of hard deletes

# Error Handling

> How errors are handled in this project.

---

## Overview

This project uses a unified exception hierarchy with global exception handlers. All API errors return consistent JSON responses with `status_code`, `detail`, and optional `code`.

---

## Error Types

### Exception Hierarchy

```python
# src/app/exceptions.py
from fastapi import HTTPException

class AppException(Exception):
    """Base application exception with HTTP response support"""
    def __init__(
        self,
        status_code: int = 400,
        detail: str = "Bad Request",
        code: str | None = None
    ):
        self.status_code = status_code
        self.detail = detail
        self.code = code or self.__class__.__name__
        super().__init__(detail)

    def to_dict(self) -> dict:
        return {
            "detail": self.detail,
            "code": self.code,
            "status_code": self.status_code
        }


class NotFoundException(AppException):
    """Resource not found (404)"""
    def __init__(self, detail: str = "Resource not found"):
        super().__init__(status_code=404, detail=detail, code="NOT_FOUND")


class PermissionDeniedException(AppException):
    """Permission denied (403)"""
    def __init__(self, detail: str = "Permission denied"):
        super().__init__(status_code=403, detail=detail, code="PERMISSION_DENIED")


class ValidationErrorException(AppException):
    """Validation error (422)"""
    def __init__(self, detail: str = "Validation error", errors: list | None = None):
        super().__init__(status_code=422, detail=detail, code="VALIDATION_ERROR")
        self.errors = errors or []

    def to_dict(self) -> dict:
        result = super().to_dict()
        if self.errors:
            result["errors"] = self.errors
        return result


class BusinessLogicException(AppException):
    """Business logic violation (400)"""
    def __init__(self, detail: str = "Business logic violation"):
        super().__init__(status_code=400, detail=detail, code="BUSINESS_LOGIC_ERROR")


class UnauthorizedException(AppException):
    """Unauthorized (401)"""
    def __init__(self, detail: str = "Not authenticated"):
        super().__init__(status_code=401, detail=detail, code="UNAUTHORIZED")
```

---

## Error Handling Patterns

### Global Exception Handlers

Register in `main.py`:

```python
# src/app/main.py
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

from app.exceptions import (
    AppException,
    NotFoundException,
    ValidationErrorException
)

@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    return JSONResponse(
        status_code=exc.status_code,
        content=exc.to_dict()
    )

@app.exception_handler(ValidationErrorException)
async def validation_exception_handler(request: Request, exc: ValidationErrorException):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "detail": exc.detail,
            "code": exc.code,
            "errors": exc.errors
        }
    )
```

### Usage in Routes

```python
# In API endpoints
from app.exceptions import NotFoundException

@router.get("/users/{user_id}")
async def get_user(user_id: int, session: AsyncSession = Depends(get_session)):
    user = await crud.get_user(session, user_id)
    if not user:
        raise NotFoundException(f"User {user_id} not found")
    return user
```

---

## API Error Responses

### Standard Error Format

All API errors return consistent JSON:

```json
{
  "detail": "Human-readable error message",
  "code": "ERROR_CODE",
  "status_code": 400,
  "errors": []  // Optional, for validation errors
}
```

### Error Code Conventions

| HTTP Status | Code Pattern | Use Case |
|-------------|--------------|----------|
| 400 | `BAD_REQUEST` | Generic client error |
| 401 | `UNAUTHORIZED` | Missing/invalid auth |
| 403 | `PERMISSION_DENIED` | Authenticated but no permission |
| 404 | `NOT_FOUND` | Resource doesn't exist |
| 422 | `VALIDATION_ERROR` | Request validation failed |
| 500 | `INTERNAL_ERROR` | Server-side error |

---

## Common Mistakes

### DO NOT

- Raise generic `Exception` in API routes
- Return different error formats in different endpoints
- Expose internal error details in production (log them instead)
- Swallow exceptions without proper handling
- Use string-based error codes

### DO

- Use specific exception types for different error categories
- Include `request_id` in error responses for tracing
- Log errors with full context before returning to client
- Use `code` field for machine-readable error identification
- Document all error responses in OpenAPI (`responses` parameter)

### Example: Proper Error Documentation

```python
@router.get(
    "/users/{user_id}",
    responses={
        200: {"model": UserResponse},
        404: {"description": "User not found", "model": ErrorResponse},
        403: {"description": "Access denied", "model": ErrorResponse}
    }
)
async def get_user(user_id: int, ...):
    ...
```

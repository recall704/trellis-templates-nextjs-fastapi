# Logging Guidelines

> How logging is done in this project.

---

## Overview

This project uses **structlog** + **loguru** for structured logging. Production logs are JSON-formatted for ELK/Loki integration. Development logs are human-readable with colors.

---

## Log Levels

| Level | When to Use |
|-------|-------------|
| `debug` | Detailed debugging info (SQL queries, variable values) |
| `info` | Normal operation events (API requests, task completions) |
| `warning` | Recoverable issues (retry attempts, degraded mode) |
| `error` | Failures that need attention (exceptions, timeouts) |
| `critical` | System-level failures (database down, OOM) |

### Usage

```python
from loguru import logger

# Basic logging
logger.info("User logged in")
logger.warning("Rate limit approaching for user {user_id}", user_id=123)
logger.error("Failed to process payment", exc_info=True)

# With context (structured logging)
logger.bind(user_id=123, request_id="abc-123").info("Processing request")
```

---

## Structured Logging

### Configuration

```python
# src/app/core/logging.py
import sys
import loguru
from loguru import logger
import structlog

def setup_logging() -> None:
    # Remove default handler
    logger.remove()

    # Development: human-readable colored output
    logger.add(
        sys.stderr,
        format="<green>{time:YYYY-MM-DD HH:mm:ss}</green> | <level>{level: <8}</level> | <cyan>{name}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> - <level>{message}</level>",
        level="DEBUG",
        colorize=True
    )

    # Production: JSON format for ELK/Loki
    logger.add(
        "logs/app.log",
        format="{time:YYYY-MM-DDTHH:mm:ssSSS} | {level} | {name}:{function}:{line} | {message}",
        level="INFO",
        rotation="100 MB",
        retention="30 days",
        compression="gz",
        serialize=True  # JSON format
    )

# Bind structlog processors
structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        structlog.processors.JSONRenderer()  # For production
    ]
)
```

---

## What to Log

### Must Log

- **API Requests**: Method, path, status code, duration, user_id
- **Authentication Events**: Login success/failure, logout, token refresh
- **Business Operations**: Data changes, state transitions, important decisions
- **External Calls**: Third-party API calls (request/response metadata)
- **Errors**: Full exception with traceback

### Example: Request Logging

```python
from fastapi import Request
from loguru import logger
import time

@app.middleware("http")
async def log_requests(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", "unknown")
    start_time = time.time()

    logger.bind(
        request_id=request_id,
        method=request.method,
        path=request.url.path
    ).info("Request started")

    response = await call_next(request)

    duration = time.time() - start_time
    logger.bind(
        status_code=response.status_code,
        duration_ms=round(duration * 1000, 2)
    ).info("Request completed")

    return response
```

---

## What NOT to Log

### Never Log

- **Passwords or hashes**: `password`, `hashed_password`, `token`, `secret`
- **API keys or secrets**: `api_key`, `private_key`, `access_token`
- **PII (Personally Identifiable Information)**: SSN, credit card numbers, full names (without consent)
- **Request/Response bodies** containing sensitive data
- **Authentication tokens** in headers (log presence only)

### Sensitive Data Handling

```python
# Always mask sensitive fields
SENSITIVE_FIELDS = {"password", "token", "secret", "api_key", "credit_card"}

def mask_sensitive_data(data: dict) -> dict:
    """Mask sensitive fields before logging"""
    masked = data.copy()
    for field in SENSITIVE_FIELDS:
        if field in masked:
            masked[field] = "***REDACTED***"
    return masked
```

---

## Log Context

### Binding Context

Always include relevant context in logs:

```python
# Good: bound context
logger.bind(user_id=user.id, order_id=order.id).info("Order created")

# Bad: unstructured message
logger.info(f"Order {order.id} created for user {user.id}")
```

### Request ID Tracking

```python
from contextvars import ContextVar
from fastapi import Request

request_id_var: ContextVar[str] = ContextVar("request_id", default="")

@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    request_id_var.set(request_id)

    with logger.contextualize(request_id=request_id):
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response
```

---

## Common Mistakes

### DO NOT

- Use `print()` for logging (use `loguru` or `structlog`)
- Log sensitive information
- Use unstructured string interpolation in logs
- Log without context (user_id, request_id)
- Leave `exc_info=False` on error logs

### DO

- Use structured logging with bound context
- Include `exc_info=True` for exceptions
- Add `request_id` to all logs for tracing
- Use appropriate log levels
- Log before and after operations for debugging

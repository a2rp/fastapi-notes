# Chapter 082 - Log Requests, Errors, and Application Events

Logs record events that help developers understand what an application did and diagnose failures. Good logs have context and useful severity levels. They should not contain passwords, access tokens, full payment data, or other secrets.

## Use Python's logging module

```python
import logging

logger = logging.getLogger(__name__)


def process_order(order_id: int) -> None:
    logger.info("Processing order", extra={"order_id": order_id})
    try:
        charge_order(order_id)
    except PaymentUnavailable:
        logger.warning("Payment provider unavailable", extra={"order_id": order_id})
        raise
```

Common levels include `DEBUG` for detailed development diagnostics, `INFO` for normal milestones, `WARNING` for recoverable concerns, `ERROR` for failed operations, and `CRITICAL` for severe conditions. Choose a level consistently so operators can filter events.

## Include request context carefully

A middleware can assign a request ID and make it available to logs. A production logging setup may use structured JSON output so a log system can filter fields. Keep the request ID separate from authentication secrets.

```python
from uuid import uuid4
from fastapi import Request


@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID") or str(uuid4())
    request.state.request_id = request_id
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

If accepting an incoming request ID, validate its length and character set before logging it, since untrusted values can create confusing or unsafe logs. A generated ID is safe for correlation.

## Log exceptions with context

```python
try:
    await perform_operation()
except ExternalServiceError:
    logger.exception("External service call failed")
    raise
```

`logger.exception()` includes the exception traceback in the log record when called inside an exception handler. Keep logs access-controlled and follow the organization's retention policy. Do not log the entire request body by default; it may contain personal or secret data.

## Avoid duplicate and noisy logs

If middleware logs every request and the server already logs requests, avoid accidental duplicate entries. Log meaningful events, include a stable request ID, and use metrics for counts and latency rather than parsing log text for every aggregate.

## Exercises with answers

1. **Which severity is appropriate for a recoverable dependency outage?**  
   **Answer:** Often `WARNING`; use `ERROR` when the operation failed and requires attention, according to your team's convention.

2. **Should a bearer token be written to logs?**  
   **Answer:** No. Tokens are credentials and can grant access to protected resources.

3. **What is a request ID useful for?**  
   **Answer:** Correlating logs and traces that belong to one request across components.

4. **Why avoid logging whole request bodies?**  
   **Answer:** They may contain passwords, personal data, or other sensitive information.

## Coding challenge: log an expected not-found result

Write a function that logs an informational event with an item ID when a lookup returns no row, then returns `None`.

**Solution:**

```python
import logging

logger = logging.getLogger(__name__)


def find_item(session, item_id: int):
    item = session.get(Item, item_id)
    if item is None:
        logger.info("Item not found", extra={"item_id": item_id})
        return None
    return item
```

**Expected behavior:** A missing item creates a useful, searchable log record containing the item ID but no secret data. The function returns `None`, allowing the route to choose a 404 response.

## Recap

- Use standard logging with consistent severity levels and useful context.
- Add a request ID for correlation and validate any client-supplied ID.
- Keep secrets and sensitive request data out of logs.
- Keep logs structured and avoid duplicate noise.

## References

- [Python logging](https://docs.python.org/3/library/logging.html)

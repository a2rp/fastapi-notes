# Chapter 044: Run Background Tasks Safely

## Work after returning a response

Some small tasks do not need to delay the response: writing a simple audit record, sending a best-effort notification, or updating a noncritical local log. FastAPI's `BackgroundTasks` lets an endpoint schedule a callable to run after the response has been sent.

```python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()

notifications = []

def record_notification(address: str, message: str):
    notifications.append({"address": address, "message": message})

@app.post("/notifications")
def request_notification(
    address: str,
    background_tasks: BackgroundTasks,
):
    background_tasks.add_task(
        record_notification,
        address,
        "Your request was received",
    )
    return {"accepted": True}
```

FastAPI sends the normal response, then executes the scheduled task in the same application process. The example list is only for learning; it is not durable storage and multiple workers do not share it.

## What background tasks are not

A background task is not a durable job queue. If the process stops, a scheduled task may be lost or interrupted. The caller also does not receive a later success/failure response. Do not use in-process tasks for important payments, long reports, retryable operations, or work that must survive restarts. Those jobs need a durable queue, worker process, retry policy, and idempotent handling.

Keep task functions short. A slow synchronous task can occupy a worker thread; a slow asynchronous task must use nonblocking I/O. Passing a database session that is closed before the task runs is unsafe; pass the minimal data needed and create any required resource within the task's own lifecycle.

## Errors and observability

An error in a task happens after the response is already sent, so the endpoint cannot change that response to report task failure. Log task failures safely, monitor them, and choose whether best-effort work can be ignored or needs a durable workflow.

## Exercises with solutions

### Exercise 1: When does the task run?

Does the endpoint wait for the background task to finish before returning its response?

**Solution:** The response is sent first; the task runs afterward in the application process.

### Exercise 2: Choose a durable queue

Should an in-process background task handle a money transfer that must never be lost?

**Solution:** No. Use a durable job or transaction workflow with retries and monitoring.

### Exercise 3: Task failure

Can a background task change a response that the client already received?

**Solution:** No. The response has already been sent; failures must be logged or handled through a separate status workflow.

## Coding challenge: Record a best-effort audit event

Schedule a simple event after accepting a request:

```python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()
events = []

def save_event(event_name: str, record_id: int):
    events.append({"event": event_name, "record_id": record_id})

@app.post("/records/{record_id}/viewed")
def mark_viewed(record_id: int, background_tasks: BackgroundTasks):
    background_tasks.add_task(save_event, "record_viewed", record_id)
    return {"accepted": True, "record_id": record_id}
```

Call the endpoint. **Expected behavior:** the response promptly confirms acceptance; the task then adds the event to the in-memory list. This is only a process-local demonstration, not an audit system suitable for production.

## Recap

Use `BackgroundTasks` for short, best-effort work that may run after the response. It runs in the application process and is not durable. For important or lengthy jobs, use a separate worker system with persistence, retries, and monitoring. Next, create real-time connections with WebSockets.

## References

- [Background tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/)

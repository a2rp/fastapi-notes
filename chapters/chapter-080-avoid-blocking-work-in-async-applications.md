# Chapter 080 - Avoid Blocking Work in Async Applications

An async endpoint can serve many requests while each awaits network or database I/O. A blocking call prevents the event loop from switching to other work on that thread. One slow blocking operation can therefore delay unrelated requests.

## Identify blocking calls

Common blocking operations include synchronous HTTP clients, filesystem calls, `time.sleep()`, and synchronous database drivers. This is a bad pattern:

```python
import time
from fastapi import FastAPI

app = FastAPI()


@app.get("/slow")
async def slow():
    time.sleep(2)  # Blocks the event loop.
    return {"done": True}
```

For simple waiting, use `await asyncio.sleep(2)`. For real network I/O, choose an async client rather than simulating async behavior around a blocking call.

## Move blocking I/O to a worker thread

When a synchronous library cannot be replaced, send its blocking operation to a worker thread:

```python
import asyncio


def read_legacy_report(report_id: int) -> dict:
    # A synchronous library call could block here.
    return {"id": report_id, "state": "ready"}


@app.get("/reports/{report_id}")
async def get_report(report_id: int):
    report = await asyncio.to_thread(read_legacy_report, report_id)
    return report
```

FastAPI projects can also use Starlette's `run_in_threadpool` utility. Do not create unbounded threads yourself for each request. Respect connection limits, timeouts, and thread-safety rules of the library.

## CPU-heavy work is different

A thread can be useful for blocking I/O, but Python CPU-heavy work may still compete for the interpreter. For long CPU tasks, consider a process pool or an external job queue. Return a job ID and let a worker process the task when it should outlive the request or needs retries.

For short work that should happen after the response, FastAPI's `BackgroundTasks` may be enough. It still runs within the application process, so it is not a durable job system: a process crash can lose the work.

## Use timeouts and limits

Every external operation should have a reasonable timeout. Limit concurrent calls to a dependency when it has capacity constraints. A timeout prevents a request from waiting forever, while a semaphore or connection pool can protect a service from too much concurrent load.

## Exercises with answers

1. **Why is `time.sleep()` harmful in an async route?**  
   **Answer:** It blocks the event-loop thread and delays all other tasks scheduled on that loop.

2. **When is `asyncio.to_thread()` useful?**  
   **Answer:** When a synchronous blocking function must be called from async code, especially for I/O-bound work.

3. **Is a thread pool always ideal for CPU-heavy Python work?**  
   **Answer:** No. A process pool or dedicated worker service may be better for CPU-heavy tasks.

4. **Are in-process background tasks durable?**  
   **Answer:** No. They can be lost if the application process stops unexpectedly.

## Coding challenge: wrap a blocking lookup

A synchronous function `lookup_customer(customer_id)` calls a legacy library. Create an async route that calls it without blocking the event loop.

**Solution:**

```python
import asyncio
from fastapi import HTTPException


@app.get("/customers/{customer_id}")
async def customer(customer_id: int):
    result = await asyncio.to_thread(lookup_customer, customer_id)
    if result is None:
        raise HTTPException(status_code=404, detail="Customer not found")
    return result
```

**Expected behavior:** The endpoint awaits the thread result while the event loop can handle other work. The route returns 404 when the lookup finds no customer. Configure timeouts and concurrency limits inside the actual legacy integration where possible.

## Recap

- Do not perform blocking I/O directly in `async def` routes.
- Prefer async libraries; use a worker thread when a synchronous I/O library is unavoidable.
- Choose processes or job workers for long CPU-heavy work.
- Use timeouts and understand that in-process background tasks are not durable.

## References

- [FastAPI async guidance](https://fastapi.tiangolo.com/async/)

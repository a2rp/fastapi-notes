# Chapter 079 - Choose Between Sync and Async Endpoints

FastAPI supports both normal `def` routes and `async def` routes. Choose based on the libraries your endpoint calls.

- Use `async def` when the work uses awaitable, non-blocking libraries and you need to await them.
- Use `def` when the route uses synchronous libraries that block while doing I/O. FastAPI runs ordinary route functions in a worker thread pool.

## Synchronous route with a synchronous client

```python
import httpx
from fastapi import FastAPI

app = FastAPI()


@app.get("/remote-status")
def remote_status():
    response = httpx.get("https://service.example/status", timeout=5.0)
    return {"remote_status": response.status_code}
```

This route uses a synchronous HTTP operation, so `def` avoids blocking the event-loop thread. In a real application, configure a trusted service URL rather than accepting an arbitrary URL from a request.

## Async route with an async client

```python
import httpx
from fastapi import FastAPI

app = FastAPI()


@app.get("/remote-status")
async def remote_status():
    async with httpx.AsyncClient(timeout=5.0) as client:
        response = await client.get("https://service.example/status")
    return {"remote_status": response.status_code}
```

The request is awaited, allowing the event loop to serve other work while network I/O is pending. In a larger application, create a reusable client during lifespan instead of creating one for every request.

## Avoid the mismatched combinations

- `async def` plus a synchronous database query can block the event loop.
- `def` plus an async client cannot directly `await` its request.
- Declaring a route `async` does not make a blocking library asynchronous.

FastAPI also supports synchronous dependencies and asynchronous dependencies. Prefer a dependency that matches its work. Keep thread-safety and resource cleanup in mind when using shared clients or database sessions.

## Exercises with answers

1. **A route uses a synchronous database driver. Should it usually be `def` or `async def`?**  
   **Answer:** `def`, so the blocking work runs in a worker thread rather than blocking the event loop.

2. **A route awaits an async HTTP client request. Which declaration fits?**  
   **Answer:** `async def`.

3. **Does adding `async` to a blocking function make it non-blocking?**  
   **Answer:** No. The underlying library must support non-blocking async I/O.

4. **What is a useful rule for choosing?**  
   **Answer:** Match the endpoint style to the I/O libraries it uses, and avoid blocking calls on the event loop.

## Coding challenge: choose the correct endpoint style

An endpoint calls a synchronous legacy function `load_report()` that takes two seconds and cannot be changed. Write the route declaration and call.

**Solution:**

```python
@app.get("/report")
def report():
    result = load_report()
    return {"report": result}
```

**Expected behavior:** FastAPI runs this synchronous route in its worker thread pool, so the blocking call does not occupy the event-loop thread. If the library later gains a proper async API, the route can be updated to `async def` and await it.

## Recap

- Both `def` and `async def` are valid FastAPI route styles.
- Sync I/O generally belongs in `def`; async I/O belongs in `async def` with `await`.
- The chosen declaration does not change the behavior of the underlying library.
- Reuse network clients and database resources where appropriate.

## References

- [FastAPI async guidance](https://fastapi.tiangolo.com/async/)

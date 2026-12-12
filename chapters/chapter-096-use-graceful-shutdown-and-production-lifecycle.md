# Chapter 096 - Use Graceful Shutdown and Production Lifecycle

When a deployment stops or replaces a process, a **graceful shutdown** gives the application time to stop accepting new work, finish in-flight requests, and release resources. Abrupt termination can interrupt requests and leave connections or background work in an uncertain state.

## Use lifespan for startup and cleanup

```python
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=5.0)
    app.state.ready = True
    try:
        yield
    finally:
        app.state.ready = False
        await app.state.http.aclose()


app = FastAPI(lifespan=lifespan)
```

Resources created at startup should have a matching cleanup step. Examples include HTTP clients, database engines, and connections to shared services. Keep startup checks bounded with timeouts; a required dependency that is unavailable may prevent the app from becoming ready.

## Configure the deployment's shutdown window

The process manager or container platform should allow enough time for in-flight requests and cleanup to finish before sending a forceful termination. Uvicorn exposes a graceful shutdown timeout setting; coordinate it with the container platform's termination grace period and the maximum request duration.

```bash
python -m uvicorn app.main:app --timeout-graceful-shutdown 25
```

The number is an example, not a universal value. If the platform kills the container after 10 seconds, a 25-second server timeout cannot complete. Align the settings across the full deployment path.

## Background jobs need their own lifecycle

An in-process task may be interrupted when its worker shuts down. For durable work, use a task queue or job system that stores work and supports retries. During shutdown, stop accepting new jobs and finish or safely release in-progress jobs according to the worker system's semantics.

## Test cleanup behavior

You can test lifespan by using `TestClient` as a context manager and checking that startup state exists inside the block and cleanup ran after it exits. Ensure the test does not depend on a real external production service.

## Exercises with answers

1. **What is graceful shutdown intended to do?**  
   **Answer:** Stop taking new work, finish ongoing work where possible, and release resources cleanly.

2. **Why must server timeout fit the platform termination window?**  
   **Answer:** The platform can force-stop the process before the server's cleanup timeout expires.

3. **Are in-process background tasks guaranteed to finish if the process stops?**  
   **Answer:** No. Use a durable job system when work must survive process termination.

4. **Name two resources lifespan can clean up.**  
   **Answer:** An async HTTP client and a database engine/pool.

## Coding challenge: verify lifespan cleanup

Write a test that enters and exits `TestClient` and checks that an app state flag is true while running and false after shutdown.

**Solution:**

```python
def test_lifespan_state():
    with TestClient(app) as client:
        assert app.state.ready is True
        assert client.get("/health").status_code == 200

    assert app.state.ready is False
```

**Expected behavior:** The lifespan startup sets readiness to true. When the context exits, shutdown resets readiness and closes resources.

## Recap

- Create and close long-lived resources through app lifespan.
- Align server graceful timeout with the container or process manager's shutdown window.
- Use durable job infrastructure for work that must survive restarts.
- Test startup and cleanup paths, not just endpoint responses.

## References

- [FastAPI lifespan events](https://fastapi.tiangolo.com/advanced/events/)

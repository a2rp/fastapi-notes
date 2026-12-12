# Chapter 043: Manage Startup and Shutdown with Lifespan

## Resources have an application lifecycle

Some resources belong to the application process rather than one request: a shared connection pool, a loaded read-only model, or a client for another service. The lifespan context manager provides setup when the app starts and cleanup when it shuts down.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.ready_message = "Application resources are ready"
    print("starting application")
    try:
        yield
    finally:
        print("closing application resources")
        app.state.ready_message = None

app = FastAPI(lifespan=lifespan)

@app.get("/status")
def status():
    return {"message": app.state.ready_message}
```

Code before `yield` runs during startup. Code after `yield` runs during shutdown. A `finally` block makes cleanup happen even when the application is stopping after an error. This code demonstrates lifecycle placement; a real database pool must be opened and closed with the database library's correct API.

## Why not initialize resources at import time?

Importing a Python module should define the application, not unexpectedly open network connections or perform expensive work. Servers, test tools, and process managers may import the module more than once. Lifespan makes resource ownership explicit and makes tests able to start and stop the app in a controlled way.

Each worker process has its own application lifespan and its own in-memory resources. A value stored in `app.state` is process-local; it is not automatically shared across multiple workers. Shared data belongs in an appropriate shared service such as a database or cache.

## Startup failures and cleanup

If a required resource cannot be created, decide whether the service should fail to start rather than serving requests in a broken state. Log a safe diagnostic and allow the startup failure to be visible to the process manager. During shutdown, use the library's close or context-manager method and avoid swallowing cleanup failures without logging.

## Exercises with solutions

### Exercise 1: Identify startup code

Which part of the lifespan function runs before the app accepts requests?

**Solution:** The code before `yield`.

### Exercise 2: Identify cleanup code

Where should a resource's close operation go?

**Solution:** After `yield`, preferably in a `finally` block or a context manager that guarantees cleanup.

### Exercise 3: Multiple workers

Is `app.state.cache` automatically shared across separate worker processes?

**Solution:** No. Each worker process has its own app state and memory.

## Coding challenge: Track application readiness

Use lifespan to set and clear a readiness flag:

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.ready = True
    try:
        yield
    finally:
        app.state.ready = False

app = FastAPI(lifespan=lifespan)

@app.get("/health")
def health():
    return {"ready": app.state.ready}
```

Run the application and request `/health`. **Expected response while running:** `{"ready":true}`. When the process shuts down, the lifespan cleanup sets the state to false. In a real app, readiness should reflect whether required resources are actually usable, not merely whether startup code ran.

## Recap

Use lifespan to allocate application-wide resources before serving and release them during shutdown. Keep initialization out of module imports, remember each worker owns separate memory, and let required startup failures surface. Next, schedule background work after a response is accepted.

## References

- [Lifespan events](https://fastapi.tiangolo.com/advanced/events/)

# Chapter 091 - Run Uvicorn and Configure Production Workers

Uvicorn is an ASGI server that can run a FastAPI application. For local development, reload mode restarts the server when source files change. Production needs deliberate process, logging, resource, and shutdown settings.

## Start a development server

From the project root:

```bash
python -m uvicorn app.main:app --reload
```

The import path `app.main:app` means “load the `app` object from `app/main.py`.” Reload is for development. It cannot be combined with Uvicorn's built-in multiple-worker option.

## Run multiple worker processes

```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

Each worker is a separate process with its own memory and its own application lifespan. Worker processes can use multiple CPU cores, but each also consumes memory and may create its own database pool and HTTP client. Start with a measured worker count and connection budget rather than copying `4` blindly.

For example, with 4 workers and a pool limit of 10 database connections per worker, the app may use up to about 40 database connections. Include other services and administrative connections in the database budget.

## Configure production deliberately

A production deployment should define and monitor:

- the number of workers and memory per worker;
- database and outbound HTTP connection limits;
- timeouts and maximum request sizes;
- log format, log level, and where logs are collected;
- health checks and graceful shutdown behavior;
- environment-specific settings and secret injection.

Do not use development reload in production. Keep the server behind the deployment's trusted ingress or proxy where appropriate, and configure forwarded headers only for trusted proxy addresses. Different hosting platforms may provide their own process manager, so follow the platform's process model rather than starting a second manager unnecessarily.

## Use an import string with workers

When starting multiple processes, use an import string so each worker can import the application. If starting Uvicorn programmatically with reload or workers, protect startup with the standard main guard:

```python
if __name__ == "__main__":
    import uvicorn
    uvicorn.run("app.main:app", host="127.0.0.1", port=8000, workers=2)
```

A command-line invocation is usually simpler for deployment. Worker integration options can change across server releases; use the current supported server interface rather than copying deprecated worker classes from old examples.

## Exercises with answers

1. **What is the purpose of `--reload`?**  
   **Answer:** It watches development files and restarts the server after changes.

2. **Can `--reload` and `--workers 4` be used together in Uvicorn?**  
   **Answer:** No. The options are mutually exclusive.

3. **Why does increasing worker count increase database load?**  
   **Answer:** Each process can create its own database connection pool.

4. **Why prefer an import string when using multiple workers?**  
   **Answer:** Each worker process can import the application independently.

## Coding challenge: estimate worker connection use

An app will run 3 worker processes, each with a SQL connection pool maximum of 12. Estimate the maximum app-side connections and name one other consumer to include in planning.

**Solution:**

```text
3 workers × 12 connections = 36 possible app-side connections
```

Also account for migration jobs, scheduled workers, administrative sessions, and other application instances.

**Expected behavior:** The team configures a database maximum that can handle the total planned connections, or lowers each worker's pool size to fit the database capacity.

## Recap

- Use reload for development and a managed process setup for production.
- Worker processes have separate memory and resource pools.
- Use import strings when running multiple workers.
- Choose workers and pool sizes from measured capacity and platform guidance.

## References

- [Uvicorn deployment](https://www.uvicorn.org/deployment/)

# Chapter 090 - Understand ASGI and Server Processes

ASGI is a Python interface for asynchronous web servers and applications. FastAPI is an ASGI application. An ASGI server receives a network request, translates it into the ASGI protocol, calls the application, and sends the response back to the client.

## The request path

```text
Client -> proxy or load balancer -> ASGI server -> FastAPI app -> dependencies and routes
```

The ASGI interface carries a scope describing the connection, receive and send callables for messages, and a lifecycle scope for application startup and shutdown. You do not normally implement that protocol directly; FastAPI and the server handle it.

## Run the app with an ASGI server

A development command might be:

```bash
python -m uvicorn app.main:app --reload
```

`app.main:app` means import the Python module `app.main` and use its `app` object. `--reload` watches files and restarts the development server. It is intended for local development, not production.

## Processes and workers

A worker is a server process that handles requests. Multiple workers can use multiple CPU cores and provide process isolation, but they also multiply memory use and connection pools. If each worker opens a database pool of 20 connections and there are 4 workers, the application may open up to roughly 80 connections, plus other consumers.

In-memory state is local to one process. A dictionary cache or local counter is not automatically shared among workers. Use a shared database or cache for state that must be common.

## Know what owns lifecycle

The server and ASGI framework coordinate application startup and shutdown. Use FastAPI lifespan for resources such as shared HTTP clients and connection pools. Ensure shutdown cleanup is awaited and keep deployment-specific server settings in configuration.

## Exercises with answers

1. **What role does an ASGI server play?**  
   **Answer:** It accepts network traffic and invokes the ASGI application using the protocol.

2. **What does `app.main:app` point to?**  
   **Answer:** The `app` object imported from the `app.main` Python module.

3. **Why is reload mode not appropriate for production?**  
   **Answer:** It watches source files and restarts for development convenience; production needs stable process management and deliberate deployment configuration.

4. **What happens to per-process in-memory state with multiple workers?**  
   **Answer:** Each worker has its own copy; changes are not automatically shared.

## Coding challenge: calculate the connection budget

Your application runs 3 workers. Each worker may open up to 15 database connections. Estimate the application's maximum pool connections.

**Solution:**

```text
3 workers × 15 connections per worker = 45 connections
```

**Expected behavior:** The database budget must account for about 45 application connections, plus migrations, administrative tools, and other services. Set pool limits based on the database's actual capacity.

## Recap

- FastAPI is an ASGI application served by an ASGI server.
- Development reload and production process management have different goals.
- Worker count multiplies memory and connection pools.
- Use shared storage for data that must be consistent across workers.

## References

- [ASGI specification](https://asgi.readthedocs.io/en/latest/)

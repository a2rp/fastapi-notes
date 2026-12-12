# Chapter 041: Add Middleware and Understand Request Flow

## What middleware does

Middleware wraps request handling for the whole application or a chosen application layer. It can inspect a request before a route runs and inspect or modify a response afterward. Common uses include request IDs, timing, security headers, and cross-origin rules. Route-specific business logic usually belongs in a dependency or endpoint, not global middleware.

A simple HTTP middleware can measure elapsed time:

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_process_time(request: Request, call_next):
    started = time.perf_counter()
    response = await call_next(request)
    elapsed = time.perf_counter() - started
    response.headers["X-Process-Time"] = f"{elapsed:.6f}"
    return response

@app.get("/hello")
def hello():
    return {"message": "Hello"}
```

The middleware receives the request and a `call_next` function. Calling and awaiting `call_next(request)` lets the request continue through the remaining middleware and route handling. The returned response can then be inspected or changed. If middleware never calls `call_next`, it must return its own response deliberately.

## Ordering and performance

Middleware is layered. The order in which middleware is added affects which layer runs first on the request and last on the response. Keep middleware small, predictable, and fast; every request pays its cost. Avoid blocking network or database calls in middleware unless the design requires them and they are implemented appropriately.

Middleware can add headers, but it should not read the entire request body casually. Consuming a request stream can prevent the route from reading it as expected. For input validation and authentication, FastAPI dependencies are often clearer because they are scoped and typed.

## Request IDs and logs

A request ID can help connect application logs for one request. If a client supplies an ID, validate its format or generate a new one; do not blindly trust an arbitrary value for log formatting. Avoid logging tokens, passwords, or full sensitive payloads.

## Exercises with solutions

### Exercise 1: Identify the middleware stages

When does middleware run relative to the route?

**Solution:** It can run before route handling and again after the route returns a response, depending on its implementation.

### Exercise 2: Continue processing

What does `await call_next(request)` do in the example?

**Solution:** It passes the request to downstream middleware and route handling and returns the resulting response.

### Exercise 3: Choose a mechanism

Should an endpoint-specific role check usually be implemented as global middleware or a dependency?

**Solution:** A dependency is usually clearer because it can be attached to specific routes and provide typed values such as the authenticated user.

## Coding challenge: Add a response marker

Add a middleware that attaches a custom header to every response:

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def mark_responses(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-App-Name"] = "Practice API"
    return response

@app.get("/status")
def status():
    return {"ready": True}
```

Request `/status`. **Expected result:** the JSON body is returned and the response includes `X-App-Name: Practice API`. Confirm an error response behavior too; middleware ordering can affect which responses pass through it.

## Recap

Middleware wraps request and response handling across an application layer. Keep it fast, understand its order, and use dependencies for route-specific logic. Avoid consuming request bodies or logging sensitive data without a deliberate design. Next, configure CORS for browser clients.

## References

- [Middleware](https://fastapi.tiangolo.com/tutorial/middleware/)

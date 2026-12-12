# Chapter 036: Compose Sub-Dependencies and Dependency Caching

## Think of dependencies as a graph

A dependency may need another dependency. For example, a route needs a current user; `get_current_user` needs a verified token; token verification needs configuration. FastAPI resolves this chain for each request and passes values upward:

```text
request -> read token -> verify token -> current user -> route
```

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()

def read_token(authorization: Annotated[str | None, Header()] = None):
    if authorization is None or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Bearer token required")
    return authorization.removeprefix("Bearer ")

def get_current_user(token: str = Depends(read_token)):
    if token != "demo-user-token":
        raise HTTPException(status_code=401, detail="Invalid token")
    return {"username": "reader", "role": "user"}

@app.get("/me")
def read_me(user: dict = Depends(get_current_user)):
    return user
```

This is only a learning flow: a fixed token is not secure authentication. A real system validates signed tokens or delegates to a trusted identity provider and handles expiration and revocation deliberately.

## Reuse the same dependency within one request

If the same dependency appears multiple times in one request's dependency graph, FastAPI normally caches its result for that request. This avoids repeating the same work, such as loading a current user. This cache does not persist between different requests and should not be treated as a shared application cache.

You can disable reuse for a particular dependency declaration with `use_cache=False`:

```python
@app.get("/time-check")
def time_check(value=Depends(read_value, use_cache=False)):
    return value
```

Only disable caching when you have a clear reason for needing a fresh call. A dependency with side effects may behave unexpectedly if reused or executed repeatedly; prefer dependencies that are predictable and focused.

## Use scopes thoughtfully

Dependency code executes as part of handling a request. It should be quick enough for the request path, and it should not leak state from one user to another. Store request-specific data in returned values or request-scoped resources, not in mutable module globals. Long-lived shared state needs concurrency-safe design.

## Exercises with solutions

### Exercise 1: Trace the dependency chain

If a route depends on `get_user`, and `get_user` depends on `read_token`, which runs first?

**Solution:** `read_token` runs first, then its result is used by `get_user`, and the route receives the user result.

### Exercise 2: Understand cache lifetime

Does FastAPI's default dependency cache mean the value is reused forever across requests?

**Solution:** No. It is normally reused within the current request's dependency graph, not as a permanent application cache.

### Exercise 3: Disable reuse

Which argument disables caching on a dependency declaration?

**Solution:** `Depends(some_dependency, use_cache=False)`.

## Coding challenge: Share one request context

Create a dependency that reads a header and returns a context used by two routes:

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()

def request_context(x_client: Annotated[str | None, Header()] = None):
    if not x_client:
        raise HTTPException(status_code=400, detail="X-Client header required")
    return {"client": x_client}

@app.get("/profile")
def profile(context: dict = Depends(request_context)):
    return {"route": "profile", **context}

@app.get("/preferences")
def preferences(context: dict = Depends(request_context)):
    return {"route": "preferences", **context}
```

Request each route with `X-Client: study-app`. **Expected result:** both receive the same request-specific context shape with `client` set to `study-app`; a missing header is rejected. Nothing is shared between separate requests unless you explicitly build such a cache.

## Recap

Dependencies form a graph resolved from the route outward. FastAPI normally reuses a dependency result within one request, not across requests. Disable that reuse only for a clear reason, and avoid mutable global state for user-specific values. Next, use classes as dependencies when a structured callable is helpful.

## References

- [Sub-dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/sub-dependencies/)

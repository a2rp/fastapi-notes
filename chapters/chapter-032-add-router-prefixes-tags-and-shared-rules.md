# Chapter 032: Add Router Prefixes, Tags, and Shared Rules

## Apply a prefix once

If every operation in a router belongs to `/articles`, set that prefix when including the router rather than repeating the segment in each decorator:

```python
from fastapi import APIRouter, FastAPI

articles = APIRouter()

@articles.get("/")
def list_articles():
    return []

@articles.get("/{article_id}")
def read_article(article_id: int):
    return {"id": article_id}

app = FastAPI()
app.include_router(articles, prefix="/articles")
```

The routes become `/articles/` and `/articles/{article_id}`. A prefix should start with `/` and should not include a trailing slash unless that is intentionally part of the route path. Be consistent about whether collection routes use `/articles` or `/articles/` to avoid surprising redirects or duplicate-looking paths.

## Organize docs with tags

Tags group related routes in interactive API documentation:

```python
app.include_router(articles, prefix="/articles", tags=["articles"])
```

You can add descriptions or examples for tags in the app metadata. Tags are documentation labels; they do not create security boundaries or affect who can call an endpoint.

## Attach shared dependencies

A router can require dependencies for every included operation:

```python
from fastapi import APIRouter, Depends, Header, HTTPException


def require_demo_key(x_demo_key: str | None = Header(default=None)):
    if x_demo_key != "practice-key":
        raise HTTPException(status_code=401, detail="Missing or invalid key")

protected = APIRouter(dependencies=[Depends(require_demo_key)])

@protected.get("/reports")
def list_reports():
    return []
```

The router-level dependency runs for its operations even if the endpoint does not need the dependency's return value. This example uses a fixed key only to demonstrate the mechanism; never use a hard-coded key as production authentication. A later security chapter builds a real authentication design.

## Configuration is composable

The main app may include one router with shared dependencies and another without them. Review the full route configuration so a sensitive endpoint is not accidentally included in a public router. Tags help readers navigate; dependencies enforce checks.

## Exercises with solutions

### Exercise 1: Build the path

A route `@router.get("/{id}")` is included with prefix `/invoices`. What full path is registered?

**Solution:** `/invoices/{id}`.

### Exercise 2: Explain tags

Do tags protect an endpoint from unauthenticated requests?

**Solution:** No. Tags organize documentation. Authentication and authorization must be implemented separately.

### Exercise 3: Shared check

Where can a dependency be attached so it applies to every route in one router?

**Solution:** In `APIRouter(dependencies=[Depends(check)])` or the matching `include_router` configuration.

## Coding challenge: Protect an admin router

Create a router with a shared header check and an admin route:

```python
from fastapi import APIRouter, Depends, FastAPI, Header, HTTPException


def require_admin_key(x_admin_key: str | None = Header(default=None)):
    if x_admin_key != "local-demo-only":
        raise HTTPException(status_code=403, detail="Admin access required")

admin = APIRouter(dependencies=[Depends(require_admin_key)])

@admin.get("/summary")
def summary():
    return {"users": 12}

app = FastAPI()
app.include_router(admin, prefix="/admin", tags=["admin"])
```

**Expected behavior:** `GET /admin/summary` without the header is rejected; a request with `X-Admin-Key: local-demo-only` succeeds. This fixed demo key is unsafe for a real service; replace it with a managed secret and proper authentication before deployment.

## Recap

Prefixes produce consistent paths, tags organize documentation, and router dependencies apply shared behavior. Tags do not enforce access. Keep shared security rules explicit and verify each protected route. Next, combine applications using mounts.

## References

- [APIRouter](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

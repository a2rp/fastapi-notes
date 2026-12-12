# Chapter 034: Understand Dependency Injection

## A dependency supplies something an operation needs

A route often needs shared behavior: current user information, a database session, pagination values, or a permission check. Copying that code into every handler is repetitive and makes changes error-prone. Dependency injection lets a handler declare what it needs and lets FastAPI call the dependency and provide its result.

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def common_filters(q: str | None = None, limit: int = 10):
    return {"q": q, "limit": limit}

@app.get("/books")
def list_books(filters: dict = Depends(common_filters)):
    return {"filters": filters, "books": []}
```

`Depends(common_filters)` tells FastAPI to call `common_filters` for the request, validate its parameters, and pass the returned dictionary as `filters`. Notice that the function is passed without calling it: use `Depends(common_filters)`, not `Depends(common_filters())`.

The dependency itself can declare path, query, header, cookie, or other dependencies. FastAPI resolves the chain and supplies the final result.

## Share behavior across endpoints

```python
@app.get("/books")
def list_books(filters: dict = Depends(common_filters)):
    return {"kind": "collection", "filters": filters}

@app.get("/authors")
def list_authors(filters: dict = Depends(common_filters)):
    return {"kind": "collection", "filters": filters}
```

Both routes reuse the same parsing logic. When a request includes `?q=river&limit=3`, each dependency invocation receives those values and returns them to its route. This is useful for common pagination, authentication, and shared resources.

If the route needs the dependency to perform a check but does not need a returned value, attach it to the route decorator or router configuration. Later chapters cover sub-dependencies, class-based dependencies, and cleanup with `yield`.

## Dependencies are ordinary Python callables

A dependency can be a function, a class, or another compatible callable. Start with small functions that do one job. A dependency should not hide important business behavior behind an unclear name; call it something descriptive such as `get_current_user` or `get_database_session`.

FastAPI can cache a dependency result within one request by default, so repeated uses of the same dependency do not necessarily repeat its work. This behavior is useful for shared sessions and authentication, and can be controlled when needed. Do not confuse request-level caching with a long-lived cache across different users or requests.

## Exercises with solutions

### Exercise 1: Find the mistake

What is wrong with `Depends(get_user())` when the goal is to let FastAPI call the dependency?

**Solution:** It calls `get_user` immediately during module setup. Pass the callable itself: `Depends(get_user)`.

### Exercise 2: Identify the injected value

If a dependency returns `{"limit": 5}`, what value does the route parameter receive?

**Solution:** The dictionary returned by that dependency.

### Exercise 3: Name a shared dependency

Which logic might be shared by several routes?

**Solution:** Examples include parsing common pagination parameters, loading the current authenticated user, or providing a database session.

## Coding challenge: Reuse pagination inputs

Create one dependency used by two collection routes:

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def pagination(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

@app.get("/books")
def list_books(page: dict = Depends(pagination)):
    return {"resource": "books", **page}

@app.get("/authors")
def list_authors(page: dict = Depends(pagination)):
    return {"resource": "authors", **page}
```

Request `/books?skip=20&limit=5` and `/authors?skip=20&limit=5`. **Expected result:** both responses contain `skip: 20` and `limit: 5`, while each has its own resource name. FastAPI parses the query values once through the reusable dependency definition.

## Recap

A dependency is a callable that supplies a value or performs shared request work. `Depends` declares it, and FastAPI resolves and injects the result. Pass the function without parentheses, keep dependencies focused, and understand that default caching is scoped to a request. Next, build reusable dependencies in more detail.

## References

- [Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)

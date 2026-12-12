# Chapter 035: Create and Use Reusable Dependencies

## A dependency can validate shared request data

A dependency function can declare ordinary FastAPI inputs. This makes it useful for common filters, headers, and checks:

```python
from fastapi import Depends, FastAPI, Query

app = FastAPI()

def page_options(
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=20, ge=1, le=100),
):
    return {"page": page, "page_size": page_size}

@app.get("/articles")
def list_articles(options: dict = Depends(page_options)):
    return {"pagination": options, "items": []}
```

The dependency's parameter declarations participate in validation and API documentation. A request with `page=0` or `page_size=500` is rejected before the handler runs. The dependency returns a dictionary, but it could return a custom object or a database session.

## Compose dependencies

A dependency can itself depend on another dependency:

```python
from fastapi import Header, HTTPException

def read_api_key(x_api_key: str | None = Header(default=None)):
    if x_api_key != "demo-value":
        raise HTTPException(status_code=401, detail="Invalid API key")
    return {"client": "demo"}

def get_client_context(client: dict = Depends(read_api_key)):
    return {"client": client["client"], "permissions": ["read"]}
```

A route can depend on `get_client_context`; FastAPI resolves `read_api_key` first. For real authentication, do not use a constant key in source code. Use securely managed secrets or a standard identity system and compare secrets safely.

## Return typed values

Giving a dependency a return type improves readability:

```python
from dataclasses import dataclass

@dataclass
class PageOptions:
    page: int
    page_size: int

def page_options(page: int = 1, page_size: int = 20) -> PageOptions:
    return PageOptions(page=page, page_size=page_size)
```

Then the route can declare `options: PageOptions = Depends(page_options)`. For larger applications, a clear type is easier to extend than a dictionary with string keys.

## Avoid doing too much in one dependency

Dependencies work best when their job is focused. A `get_current_user` dependency can authenticate a request; a service can apply business rules; a repository can query storage. Keeping these responsibilities distinct makes testing and future changes easier. Do not hide a long workflow behind a dependency with a vague name.

## Exercises with solutions

### Exercise 1: Validate a page size

How can `page_size` be constrained to 1–100 inclusive in a dependency?

**Solution:** Declare it as `page_size: int = Query(default=20, ge=1, le=100)`.

### Exercise 2: Compose checks

If dependency B declares `Depends(A)`, which dependency is resolved first?

**Solution:** A is resolved so its result can be passed to B.

### Exercise 3: Choose a return type

Why might a dataclass be clearer than a dictionary for a dependency result with several stable fields?

**Solution:** The dataclass names its fields and gives the returned shape an explicit type, making usage easier to understand and refactor.

## Coding challenge: Shared search options

Create a dependency that parses a query and a page size, then use it for two endpoints:

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query
from pydantic import BaseModel

app = FastAPI()

class SearchOptions(BaseModel):
    q: str | None
    limit: int

def search_options(
    q: str | None = None,
    limit: Annotated[int, Query(ge=1, le=25)] = 10,
) -> SearchOptions:
    return SearchOptions(q=q, limit=limit)

@app.get("/books")
def search_books(options: SearchOptions = Depends(search_options)):
    return {"type": "books", **options.model_dump()}

@app.get("/authors")
def search_authors(options: SearchOptions = Depends(search_options)):
    return {"type": "authors", **options.model_dump()}
```

Try `/books?q=river&limit=3` and `/authors?limit=0`. **Expected behavior:** the first returns parsed options; the second is rejected because the limit is below one.

## Recap

Dependencies can parse and validate inputs, return typed shared context, and compose with other dependencies. Keep each dependency focused and avoid hard-coded authentication secrets. Next, explore sub-dependencies and how FastAPI resolves repeated dependencies.

## References

- [Classes as dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/classes-as-dependencies/)

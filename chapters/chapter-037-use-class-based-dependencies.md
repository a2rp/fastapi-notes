# Chapter 037: Use Class-Based Dependencies

## A class can be a dependency callable

A class can collect several related inputs or options. FastAPI calls the class to create an instance and injects that instance into the route:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

class CommonFilters:
    def __init__(self, q: str | None = None, limit: int = 10):
        self.q = q
        self.limit = limit

@app.get("/books")
def list_books(filters: Annotated[CommonFilters, Depends()]):
    return {"q": filters.q, "limit": filters.limit}
```

`Depends()` with no argument uses the annotated class as the dependency. FastAPI inspects its constructor parameters, reads them from the request as appropriate, and creates a `CommonFilters` object. A request to `/books?q=river&limit=5` gives an object with those values.

You can also write `Depends(CommonFilters)`. The explicit form is often useful when an annotation is less obvious. Use whichever style makes the dependency easiest to read.

## When a class helps

A class is useful when a dependency result naturally groups several fields and behavior. It is not automatically better than a function. A small function returning a small value is often clearer. Keep constructors lightweight and avoid doing database writes, network requests, or other surprising side effects just by constructing the dependency.

A dependency class can itself use `Depends` in its constructor:

```python
from fastapi import Header, HTTPException

class ClientInfo:
    def __init__(self, x_client: str | None = Header(default=None)):
        if not x_client:
            raise HTTPException(status_code=400, detail="X-Client is required")
        self.name = x_client
```

FastAPI can inspect supported parameter declarations and provide the header. For complicated behavior, a small function may be easier to test and maintain.

## Exercises with solutions

### Exercise 1: What gets injected?

In the example, does the route receive the class itself or an instance?

**Solution:** It receives an instance created for the request, with `q` and `limit` populated.

### Exercise 2: Add a default

What is the default `limit` if a request omits it?

**Solution:** 10, as specified in the constructor.

### Exercise 3: Choose a callable

Should every dependency be converted into a class?

**Solution:** No. Use a function for simple behavior; use a class when grouped state or related options make it clearer.

## Coding challenge: Group pagination parameters

Use a class to collect page and page size:

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query

app = FastAPI()

class Pagination:
    def __init__(
        self,
        page: Annotated[int, Query(ge=1)] = 1,
        size: Annotated[int, Query(ge=1, le=100)] = 20,
    ):
        self.page = page
        self.size = size

@app.get("/articles")
def list_articles(pagination: Annotated[Pagination, Depends()]):
    return {
        "page": pagination.page,
        "size": pagination.size,
    }
```

Request `/articles?page=2&size=5`. **Expected response:** `{"page":2,"size":5}`. A size of zero or above 100 is rejected by validation before the route runs.

## Recap

FastAPI can treat a class as a dependency and create an instance from request inputs. Use class dependencies when they make a group of values easier to manage; simple functions remain a good default. Next, manage resources that need cleanup with `yield` dependencies.

## References

- [Classes as dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/classes-as-dependencies/)

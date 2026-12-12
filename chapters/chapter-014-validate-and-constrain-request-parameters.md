# Chapter 014: Validate and Constrain Request Parameters

## Validation protects the operation contract

Type hints check basic shapes, but many APIs need extra rules. A page number should be positive, a page size should have an upper bound, and a short code may need a limited length. FastAPI's `Path` and `Query` helpers attach these constraints to parameters. Invalid input is rejected before the route function runs.

Use `Annotated` to keep the Python type and its API metadata together:

```python
from typing import Annotated
from fastapi import FastAPI, Path, Query

app = FastAPI()

@app.get("/products/{product_id}")
def read_product(
    product_id: Annotated[int, Path(gt=0)],
    search: Annotated[str | None, Query(min_length=2, max_length=40)] = None,
):
    return {"product_id": product_id, "search": search}
```

`gt=0` means greater than zero. For a page size, use `ge` and `le` (greater than or equal to, less than or equal to):

```python
@app.get("/items")
def list_items(
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    offset: Annotated[int, Query(ge=0)] = 0,
):
    return {"limit": limit, "offset": offset}
```

A request may omit both values and receive defaults. `limit=0` or `offset=-1` fails validation.

## Validate text lengths and patterns

`min_length` and `max_length` are useful for user-facing text. A pattern can restrict text to a format such as a short category code:

```python
@app.get("/categories")
def read_category(
    code: Annotated[str, Query(min_length=2, max_length=8, pattern="^[a-z0-9-]+$")]
):
    return {"code": code}
```

A pattern is a regular expression. Keep it readable and do not treat it as a replacement for business rules. For example, a syntactically acceptable email string does not prove that a mailbox exists or belongs to the user.

## Improve generated documentation

Parameter helpers can include descriptions and examples:

```python
limit: Annotated[
    int,
    Query(ge=1, le=100, description="Maximum number of records to return"),
] = 20
```

The generated docs can show the accepted range, allowing a client developer to discover the contract without reading the implementation. Validation error responses also identify which location and input failed.

## Validation is not authorization or existence checking

A positive integer `product_id` is valid in shape, but it may not exist. A well-formed `user_id` does not prove that the caller may access that user. After validating basic input, the application still needs to look up resources and enforce permissions.

## Exercises with solutions

### Exercise 1: Require positive values

Which constraint rejects zero and negative IDs?

**Solution:** `Path(gt=0)` for a path parameter, or `Query(gt=0)` for a query parameter.

### Exercise 2: Bound a page size

Set `limit` to allow values from 1 through 50 inclusive.

**Solution:** `Query(ge=1, le=50)`.

### Exercise 3: Check a string length

Allow a search term of at least 3 and at most 30 characters.

**Solution:** `Query(min_length=3, max_length=30)`.

### Exercise 4: Explain the limit

Does `Path(gt=0)` guarantee that a matching record exists?

**Solution:** No. It only ensures that the path value is a positive number. The route must look up the resource.

## Coding challenge: Validate a search endpoint

Create a route with an optional search term of 2–40 characters, a page size between 1 and 50, and a nonnegative offset:

```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/search")
def search(
    q: Annotated[str | None, Query(min_length=2, max_length=40)] = None,
    limit: Annotated[int, Query(ge=1, le=50)] = 10,
    offset: Annotated[int, Query(ge=0)] = 0,
):
    return {"q": q, "limit": limit, "offset": offset}
```

Try `/search`, `/search?q=x`, `/search?limit=80`, and `/search?offset=-1`. **Expected behavior:** the first succeeds with defaults; each of the other three violates one declared constraint and returns a validation response.

## Recap

Use type hints for basic conversion and `Path` or `Query` constraints for numeric ranges, text lengths, and patterns. Explain constraints with descriptions. Validation checks the request's shape; it does not prove that a resource exists or that a user is authorized. Next, receive structured JSON request bodies.

## References

- [Query parameter validation](https://fastapi.tiangolo.com/tutorial/query-params-str-validations/)

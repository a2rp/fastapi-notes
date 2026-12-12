# Chapter 011: Understand Path Parameters

## A value inside the path

A path parameter is a variable part of a URL path. Put its name in braces in the route, then declare a matching function parameter:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/products/{product_id}")
def read_product(product_id: int):
    return {"product_id": product_id}
```

A request to `/products/42` calls the function with the integer `42`. The names must match: `{product_id}` maps to `product_id`. Since the annotation is `int`, FastAPI validates and converts the text from the URL. A request to `/products/blue` cannot be converted to an integer, so the function is not called and the client receives a validation error.

## Use the right type

Path values arrive as text in the URL, but annotations tell FastAPI how to interpret them:

```python
@app.get("/members/{username}")
def read_member(username: str):
    return {"username": username}

@app.get("/orders/{order_id}")
def read_order(order_id: int):
    return {"order_id": order_id}
```

A UUID path value can be declared with Python's UUID type:

```python
from uuid import UUID

@app.get("/jobs/{job_id}")
def read_job(job_id: UUID):
    return {"job_id": str(job_id)}
```

Choose a type that matches the identifier your application actually uses. Type conversion validates its shape; it does not prove that a database record exists.

## Route order can matter

When two paths overlap, declare a fixed route before a route with a broad parameter:

```python
@app.get("/users/me")
def read_current_user():
    return {"user": "current"}

@app.get("/users/{username}")
def read_user(username: str):
    return {"username": username}
```

The fixed `/users/me` route should be registered first so `me` is treated as the special route rather than as a username. Designing non-overlapping paths is even better when possible.

## Use Path for validation and documentation

FastAPI's `Path` helper can apply constraints and descriptions to a path parameter:

```python
from typing import Annotated
from fastapi import Path

@app.get("/products/{product_id}")
def read_product(
    product_id: Annotated[int, Path(gt=0, description="Positive product identifier")]
):
    return {"product_id": product_id}
```

`gt=0` means the value must be greater than zero. The annotated parameter is validated and its description appears in generated documentation. A plain `int` annotation is enough for a first route; add constraints when they represent real rules.

## Multiple parameters

A path can include more than one parameter:

```python
@app.get("/stores/{store_id}/products/{product_id}")
def read_store_product(store_id: int, product_id: int):
    return {"store_id": store_id, "product_id": product_id}
```

FastAPI matches parameter names and types. A request to `/stores/3/products/42` provides `store_id=3` and `product_id=42`.

## Exercises with solutions

### Exercise 1: Match the parameter

For `@app.get("/articles/{article_id}")`, what function parameter should receive the path value?

**Solution:** A parameter named `article_id`, such as `def read_article(article_id: int):`.

### Exercise 2: Predict validation

What happens if an `int` path parameter receives `/orders/abc`?

**Solution:** FastAPI returns a request validation error because `abc` cannot be converted to an integer; the handler does not run.

### Exercise 3: Identify a limitation

Does `product_id: int` prove that the product exists in storage?

**Solution:** No. It validates only that the path value can be interpreted as an integer. The handler must look up the product and handle a missing record.

## Coding challenge: Read a chapter by ID

Create a route accepting a positive integer chapter ID. Complete solution:

```python
from typing import Annotated
from fastapi import FastAPI, Path

app = FastAPI()

@app.get("/chapters/{chapter_id}")
def read_chapter(
    chapter_id: Annotated[int, Path(gt=0, description="Chapter number")]
):
    return {"chapter_id": chapter_id, "title": f"Chapter {chapter_id}"}
```

Try `/chapters/3`, `/chapters/0`, and `/chapters/abc`. **Expected behavior:** 3 succeeds; 0 fails the positive-number constraint; and `abc` fails integer conversion. These checks validate the request shape, not whether a real chapter exists.

## Recap

Braces mark path parameters, matching function parameters receive their values, and type hints enable conversion and validation. Use fixed routes before overlapping variable routes, and remember that a valid identifier may still refer to a missing record. Next, use query parameters to filter or control collection results.

## References

- [Path parameters](https://fastapi.tiangolo.com/tutorial/path-params/)

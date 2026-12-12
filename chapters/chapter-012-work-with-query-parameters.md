# Chapter 012: Work with Query Parameters

## Values after the question mark

Query parameters are key-value pairs in a URL after `?`. Separate multiple pairs with `&`:

```text
/products?category=books&limit=5
```

Here, `category` is `books` and `limit` is `5`. Query parameters are useful for filtering, sorting, searching, and pagination. They usually refine a collection rather than identify one individual resource.

## Declare query parameters in a route

FastAPI treats a function parameter as a query parameter when it is not part of the route path and is not declared as a request body model:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/products")
def list_products(category: str, limit: int):
    return {"category": category, "limit": limit}
```

Request `/products?category=books&limit=5`; FastAPI supplies `category="books"` and `limit=5`. The `int` annotation converts and validates the number. If a required query value is missing or cannot be converted, FastAPI returns a validation response without calling the function.

## Filter a collection

```python
products = [
    {"id": 1, "name": "Notebook", "category": "stationery", "price": 4.5},
    {"id": 2, "name": "Novel", "category": "books", "price": 12.0},
    {"id": 3, "name": "Pencil", "category": "stationery", "price": 1.2},
]

@app.get("/products")
def list_products(category: str | None = None):
    if category is None:
        return products
    return [p for p in products if p["category"] == category]
```

Now `/products` returns everything, while `/products?category=books` returns only matching items. A later chapter introduces `Query` constraints, and another covers more complete pagination patterns.

## Booleans, lists, and defaults

Boolean query parameters can represent switches:

```python
@app.get("/products")
def list_products(available_only: bool = False):
    return {"available_only": available_only}
```

A request such as `/products?available_only=true` supplies `True`; omitting the value uses the default `False`. FastAPI recognizes common true/false spellings and validates the value.

A query parameter can accept multiple values:

```python
@app.get("/search")
def search(tags: list[str] | None = None):
    return {"tags": tags or []}
```

Request `/search?tags=python&tags=api`; the function receives `['python', 'api']`. Use repeated keys when the client needs to send a list.

## Query parameters are visible

Query values are part of the URL and may appear in browser history, server logs, and monitoring records. Do not put passwords, bearer tokens, or other secrets in a query string. Use appropriate headers or request bodies for sensitive values.

## Exercises with solutions

### Exercise 1: Read the URL

In `/articles?author=Ravi&page=2`, what values should `author: str` and `page: int` receive?

**Solution:** `author` receives `"Ravi"`; `page` receives integer `2`.

### Exercise 2: Make a filter optional

What default makes `category` optional?

**Solution:** `category: str | None = None`.

### Exercise 3: Send a list

How can a client send two values to `tags: list[str]`?

**Solution:** Repeat the key, for example `?tags=beginner&tags=python`.

### Exercise 4: Protect sensitive data

Should an API place a password in `?password=...`?

**Solution:** No. Query strings can be recorded in URLs and logs. Use a secure request body or the proper authentication mechanism instead.

## Coding challenge: Search a small catalog

Support optional name search and an integer maximum result count:

```python
from fastapi import FastAPI, Query

app = FastAPI()
items = ["Notebook", "Pencil", "Blue folder", "Pen"]

@app.get("/items")
def search_items(q: str | None = None, limit: int = Query(default=10, ge=1, le=50)):
    matches = items
    if q:
        matches = [item for item in items if q.lower() in item.lower()]
    return matches[:limit]
```

Try `/items?q=pen`, `/items?limit=2`, and `/items?limit=0`. **Expected behavior:** search is case-insensitive; the limit defaults to 10; and a limit below 1 is rejected by validation. This exercise previews parameter constraints from a later chapter.

## Recap

Query parameters follow `?`, and multiple values are separated by `&`. FastAPI derives their types from annotations, supports defaults and repeated list values, and validates conversions. Keep secrets out of URLs. Next, learn how optional values and defaults work in more detail.

## References

- [Query parameters](https://fastapi.tiangolo.com/tutorial/query-params/)

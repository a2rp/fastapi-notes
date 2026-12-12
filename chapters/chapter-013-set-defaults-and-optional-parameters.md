# Chapter 013: Set Defaults and Optional Parameters

## Required and optional inputs

A function parameter without a default is required. A parameter with a default can be omitted from the request:

```python
@app.get("/greet")
def greet(name: str, formal: bool = False):
    if formal:
        return {"message": f"Good day, {name}."}
    return {"message": f"Hi, {name}!"}
```

`name` is required. `formal` is optional and defaults to `False`. A request to `/greet?name=Asha` uses the default. `/greet?name=Asha&formal=true` supplies `True`.

Python requires parameters without defaults to come before parameters with defaults. This is valid:

```python
def find_items(category: str, limit: int = 10):
    ...
```

This is invalid Python because a required parameter follows a default parameter:

```python
# Invalid: def find_items(limit: int = 10, category: str):
```

## Optional does not always mean nullable

An optional query parameter often means the client may omit it:

```python
@app.get("/search")
def search(q: str | None = None):
    return {"query": q}
```

When `q` is omitted, it is `None`. The type `str | None` says the value may be text or `None`; the default `None` makes it not required. In Python versions before 3.10, `Optional[str]` or `Union[str, None]` expresses the same idea.

A parameter can permit `None` but still be required if it has no default. In normal API design, be precise about both questions: may the input be omitted, and may its value explicitly be null? These are related but separate concepts. For query parameters, omitting a key is usually clearer than sending the literal text `null`.

## Use a sentinel when omission matters

Sometimes an update endpoint must distinguish “the client omitted this field” from “the client explicitly set this field to null.” Pydantic models track which fields were supplied, and the route can use that information for PATCH behavior. Do not use a simple default of `None` if your logic needs to tell those two cases apart. Later request-model chapters show partial updates with `model_dump(exclude_unset=True)`.

## Defaults should be safe and intentional

Use immutable defaults such as numbers, strings, booleans, `None`, and immutable tuples. For mutable collections, use a factory so each request receives a fresh value. Pydantic models use `Field(default_factory=list)` for this purpose. A default list created once and shared accidentally can cause one request's changes to affect another.

## Exercises with solutions

### Exercise 1: Identify required inputs

In `def list_orders(customer_id: int, limit: int = 20):`, which query input is required?

**Solution:** `customer_id` is required; `limit` is optional and defaults to 20.

### Exercise 2: Make a search term optional

Write a parameter declaration for an optional string query named `q` that defaults to no value.

**Solution:** `q: str | None = None`.

### Exercise 3: Spot invalid Python ordering

Why is `def read(limit: int = 10, category: str):` invalid?

**Solution:** A required parameter cannot follow a parameter with a default in a Python function signature. Put `category` first.

### Exercise 4: Explain the default

What value does `enabled` receive if a request omits it in `enabled: bool = True`?

**Solution:** The Boolean value `True`.

## Coding challenge: Optional greeting and bounded count

Create a route where `name` is optional and `shout` defaults to false. Complete solution:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/greeting")
def greeting(name: str = "friend", shout: bool = False):
    message = f"Hello, {name}!"
    if shout:
        message = message.upper()
    return {"message": message}
```

Try `/greeting`, `/greeting?name=Ravi`, and `/greeting?name=Ravi&shout=true`. **Expected responses:** the default says `Hello, friend!`; the second uses Ravi; the third returns `HELLO, RAVI!`.

## Recap

A missing default means required input; a default value makes the input optional. A union with `None` describes nullable values, while the default describes whether omission is allowed. Use safe defaults and preserve the distinction between omitted and explicitly supplied fields when updates need it. Next, add constraints and clearer validation messages.

## References

- [Query parameters](https://fastapi.tiangolo.com/tutorial/query-params/)

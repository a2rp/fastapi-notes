# Chapter 008: Build Your First Path Operation

## Route, method, and operation function

A path operation connects an HTTP method and URL path to a Python function. The term *path* means the part of a URL after the host and port. In `http://127.0.0.1:8000/notes`, the path is `/notes`.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/notes")
def read_notes():
    return ["Plan the week", "Practice Python"]
```

`@app.get("/notes")` is a decorator. It registers the function below it as the handler for GET requests to `/notes`. `read_notes` is an ordinary Python function. FastAPI calls it when a matching request arrives. The function's returned list is converted into JSON.

The same idea works with another method:

```python
@app.post("/notes")
def create_note():
    return {"message": "A note was accepted"}
```

This example does not yet accept or store a note; it only demonstrates registering a POST operation. Later chapters add validated request bodies and storage.

## Return useful data

You can return dictionaries, lists, strings, numbers, and typed response models. For example:

```python
@app.get("/about")
def about():
    return {
        "name": "Study Notes API",
        "active": True,
        "chapter_count": 8,
    }
```

FastAPI converts supported Python values into a response, usually JSON. Avoid returning internal objects that should not be visible to a client. Response models later provide an explicit output contract.

## Add a short description

A function docstring can become useful operation documentation:

```python
@app.get("/version")
def read_version():
    """Return the API's practice version."""
    return {"version": "0.1.0"}
```

You can also pass options to the decorator, such as a summary or tags, to organize generated docs. Keep a route's purpose clear and use a name that describes the action or result.

## Synchronous and asynchronous handlers

A regular `def` handler is appropriate for ordinary synchronous work:

```python
@app.get("/message")
def read_message():
    return {"text": "Good morning"}
```

An `async def` handler is useful when it awaits asynchronous I/O:

```python
@app.get("/async-message")
async def read_async_message():
    return {"text": "Ready"}
```

This second handler has no `await`, so it does not gain a benefit from being async. Do not choose `async def` merely because it looks modern. Later chapters explain how to work safely with blocking and asynchronous code.

## Common mistakes

- Forgetting the `@` in `@app.get(...)` means the function is not registered as a route.
- Writing `@app.get("notes")` without a leading slash creates an unclear or invalid path; use `/notes`.
- Calling `read_notes()` directly tests a Python function, not the HTTP request path, headers, validation, or response status.
- Returning a Python value does not make it persistent. An in-memory value disappears when the process restarts.

## Exercises with solutions

### Exercise 1: Identify the handler

Which function handles GET `/about` in the example above?

**Solution:** `about()`.

### Exercise 2: Add the missing decorator

Complete the decorator so a function called `list_games` handles GET `/games`.

**Solution:** `@app.get("/games")`.

### Exercise 3: Predict the JSON

What does `return {"active": True}` produce for a JSON client?

**Solution:** `{"active":true}`.

## Coding challenge: Create three read-only routes

Create routes for a welcome message, a list of colors, and an API version:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def welcome():
    return {"message": "Welcome"}

@app.get("/colors")
def list_colors():
    return ["indigo", "coral", "mint"]

@app.get("/version")
def version():
    return {"version": "1.0.0"}
```

**Expected results:** `/` returns a message object, `/colors` returns a JSON array, and `/version` returns a version object. Try every route while the server is running.

## Recap

A decorator registers a method and path, and the function below it computes a response. Start with simple `def` handlers, return values that are safe for clients, and test through HTTP when you want to verify the route. The next chapter compares HTTP methods and their intended behavior.

## References

- [Path operation decorators](https://fastapi.tiangolo.com/tutorial/first-steps/)

# Chapter 026: Handle Errors and Raise HTTP Exceptions

## Choose an HTTP error that explains the outcome

A successful response is not appropriate for every request. If a resource does not exist, return `404 Not Found`. If a request is malformed, validation can return a client error. If a user is authenticated but lacks permission, use `403 Forbidden`. Meaningful status codes let clients react without parsing an arbitrary message.

FastAPI provides `HTTPException` for expected HTTP errors:

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()
items = {1: {"id": 1, "name": "Pencil"}}

@app.get("/items/{item_id}")
def read_item(item_id: int):
    item = items.get(item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return item
```

Raise the exception; do not return it. FastAPI stops the normal route flow and sends the declared status and detail as an error response. A request for `/items/1` returns the item. `/items/99` returns a 404 response.

## Expected errors versus programming errors

A missing record is an expected condition that the route can explain. A misspelled variable or an unexpected database outage is a different class of problem. Do not catch every exception and pretend the request succeeded. Let unexpected failures be visible in server logs, while returning a safe server-error response to clients.

Never send stack traces, database credentials, private file paths, or raw exception details to a public client. Log enough server-side context to diagnose the problem, while keeping secrets out of logs as well.

## Add headers or structured details

An `HTTPException` can include headers when the protocol requires them:

```python
raise HTTPException(
    status_code=401,
    detail="Authentication required",
    headers={"WWW-Authenticate": "Bearer"},
)
```

The response body contains a `detail` value. Keep it stable enough for a client to display or handle, but do not make clients depend on internal wording when a machine-readable error code would be more appropriate.

## Exercises with solutions

### Exercise 1: Missing resource

Which status should a route return when a requested book ID is not found?

**Solution:** `404 Not Found`.

### Exercise 2: Raise versus return

Should a route `return HTTPException(...)` or `raise HTTPException(...)`?

**Solution:** Raise it with `raise HTTPException(...)` so FastAPI handles it as an HTTP error.

### Exercise 3: Protect internal details

Should a public response include a database connection string when a query fails?

**Solution:** No. Keep sensitive diagnostic details in appropriately protected logs and send the client a safe error response.

## Coding challenge: Build a safe lookup endpoint

Return an item when it exists and raise a 404 otherwise:

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()
items = {
    1: {"id": 1, "name": "Pencil"},
    2: {"id": 2, "name": "Notebook"},
}

@app.get("/items/{item_id}")
def read_item(item_id: int):
    item = items.get(item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return item
```

Request `/items/2` and `/items/8`. **Expected behavior:** ID 2 returns its item with 200; ID 8 returns a 404 response with a safe detail. The route does not expose storage internals.

## Recap

Use `HTTPException` for expected HTTP failures, raise it rather than returning it, and choose a status that matches the situation. Keep sensitive diagnostics server-side. Next, accept form-encoded data when an API needs it.

## References

- [Handling errors](https://fastapi.tiangolo.com/tutorial/handling-errors/)

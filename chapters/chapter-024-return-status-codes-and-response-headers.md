# Chapter 024: Return Status Codes and Response Headers

## Status code and body have different jobs

The status code summarizes the result of an HTTP request. The response body carries details. A successful read commonly returns `200 OK`; successful creation commonly returns `201 Created`; successful deletion with no body can return `204 No Content`. Validation failures commonly use a client-error status, and missing resources should use `404 Not Found`.

Declare a status code in a route decorator:

```python
from fastapi import FastAPI, status

app = FastAPI()

@app.post("/notes", status_code=status.HTTP_201_CREATED)
def create_note():
    return {"id": 1, "title": "First note"}
```

The named constants help code communicate intent. Integer codes such as `201` also work, but named constants are easier to recognize.

## Set response headers

Headers carry metadata about a request or response. Use FastAPI's `Response` object to set a response header while still returning ordinary data:

```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.get("/version")
def version(response: Response):
    response.headers["X-API-Version"] = "1"
    return {"version": "1"}
```

Header names are case-insensitive in HTTP. Custom headers often use the `X-` prefix for application-specific metadata, though a prefix is not required for a custom name. Never place secrets in response headers without a well-understood security design.

## Return no content

A delete operation that should have no body can declare `204` and return an empty response:

```python
from fastapi import Response, status

@app.delete("/notes/{note_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_note(note_id: int):
    # Remove the record here.
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Do not return a JSON object with a 204 response; the status means there is no response content. If clients need a confirmation body, choose a status such as 200 instead.

## Use headers consistently

Headers can express caching rules, content formats, correlation IDs, and authentication information. Use standard headers where they exist, follow their expected syntax, and document custom headers. A response's `Content-Type` describes its body format; FastAPI sets it for normal JSON responses.

## Exercises with solutions

### Exercise 1: Choose a creation status

What status code is conventional when a POST request successfully creates a resource?

**Solution:** `201 Created`.

### Exercise 2: Add a header

How can a route set `X-Request-Group` to `practice`?

**Solution:** Accept `response: Response`, then set `response.headers["X-Request-Group"] = "practice"`.

### Exercise 3: Choose a no-body status

What status should a successful delete use when it returns no response body?

**Solution:** `204 No Content`.

## Coding challenge: Create a note and return metadata

Return a created note with a status and a custom header:

```python
from fastapi import FastAPI, Response, status

app = FastAPI()

@app.post("/notes", status_code=status.HTTP_201_CREATED)
def create_note(response: Response):
    response.headers["X-Note-Store"] = "memory"
    return {"id": 1, "title": "Remember to practice"}
```

**Expected behavior:** the response status is 201, its JSON body contains the note, and its headers include `X-Note-Store: memory`. The example uses memory only and does not persist the note.

## Recap

Status codes communicate outcome; headers describe response metadata; the body carries data. Use 201 for creation and 204 only when returning no body. Choose codes and headers that match the API's documented behavior. Next, read and set request headers and cookies.

## References

- [Response status code](https://fastapi.tiangolo.com/tutorial/response-status-code/)

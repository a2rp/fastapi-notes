# Chapter 015: Read JSON Request Bodies

## When a request body is useful

A path identifies a resource, and query parameters commonly filter or configure a read. A request body carries structured data, commonly when creating or updating something. Clients normally send JSON with a `Content-Type: application/json` header.

Example body:

```json
{
  "title": "Practice APIs",
  "priority": 2,
  "done": false
}
```

In FastAPI, define a Pydantic model for the expected shape. Declare it as a function parameter:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class TaskInput(BaseModel):
    title: str
    priority: int
    done: bool = False

@app.post("/tasks")
def create_task(task: TaskInput):
    return {"title": task.title, "priority": task.priority, "done": task.done}
```

Send the JSON body to `POST /tasks`. FastAPI reads and parses the JSON, validates that `title` is text and `priority` is an integer, and creates a `TaskInput` object. The handler receives that object as `task`. If `done` is omitted, its default is `False`.

## Invalid input gets rejected

These request bodies do not match the declared model:

```json
{"title": "Practice APIs"}
```

This is missing required `priority`.

```json
{"title": "Practice APIs", "priority": "urgent"}
```

This supplies text where an integer is expected. FastAPI returns a validation response and does not call the handler. It is better to define a precise input model than to accept arbitrary dictionaries and manually discover missing fields later.

## Combine body, path, and query values

A handler can receive more than one kind of input:

```python
@app.put("/tasks/{task_id}")
def replace_task(task_id: int, task: TaskInput, notify: bool = False):
    return {"id": task_id, "task": task, "notify": notify}
```

Here `task_id` comes from the path, `task` comes from the JSON body, and `notify` is a query parameter because it is a simple value not included in the path or a model. This makes the source of each input predictable.

## Do not confuse JSON with a Python dictionary

A request body arrives as bytes over HTTP and is parsed from JSON. A dictionary in your Python code is already an in-memory value. Clients must send valid JSON syntax: double-quoted property names and string values, lowercase `true`/`false`, and `null` for an empty JSON value. Python syntax such as `{'done': True}` is not valid JSON.

## Exercises with solutions

### Exercise 1: Identify the body field

For `def create_task(task: TaskInput):`, where does `task` come from?

**Solution:** From the request body, parsed and validated as a `TaskInput` model.

### Exercise 2: Find the required fields

Given the model above, which fields must be present in a request body?

**Solution:** `title` and `priority`; `done` has a default and may be omitted.

### Exercise 3: Fix JSON syntax

Is `{'active': True}` valid JSON? If not, correct it.

**Solution:** It is Python dictionary syntax, not JSON. Valid JSON is `{"active": true}`.

## Coding challenge: Accept a new book

Create a POST endpoint that accepts a title and page count, then returns them with an ID:

```python
from fastapi import FastAPI, status
from pydantic import BaseModel

app = FastAPI()

class BookInput(BaseModel):
    title: str
    pages: int

@app.post("/books", status_code=status.HTTP_201_CREATED)
def create_book(book: BookInput):
    return {"id": 1, "title": book.title, "pages": book.pages}
```

Send `{"title":"Small Gardens", "pages":120}` as JSON. **Expected response:** `{"id":1,"title":"Small Gardens","pages":120}` with status `201`. Try omitting `pages`; validation should reject the request before the function runs.

## Recap

Use a Pydantic model to describe the JSON shape accepted by an endpoint. FastAPI parses and validates the body, creates a model instance, and reports invalid input before the handler executes. Keep body, path, and query inputs distinct. Next, learn how Pydantic models describe data in more detail.

## References

- [Request body](https://fastapi.tiangolo.com/tutorial/body/)

# Chapter 009: Use HTTP Methods Correctly

## Choose the method by intent

The same resource can support several operations. HTTP methods communicate the intended action, while the path identifies the resource. A predictable API uses both consistently.

```text
GET    /tasks       read the task collection
POST   /tasks       create a task
GET    /tasks/7     read task 7
PUT    /tasks/7     replace task 7
PATCH  /tasks/7     update selected task fields
DELETE /tasks/7     delete task 7
```

A route for reading should not unexpectedly change data. Clients, browser caches, monitoring systems, and automated tools assume GET is safe to repeat. A POST request commonly creates a new resource and returns the created data. PUT represents replacement of the target resource; PATCH represents a partial update. DELETE removes or deactivates the target, depending on an API's documented rules.

## Idempotence and retries

An operation is idempotent when repeating the same request has the same intended final effect as performing it once. A GET is safe and idempotent. Setting a record to the same full value with PUT is normally idempotent. A client retrying a POST after a timeout might accidentally create duplicates, because the server may have completed the first request even though the client did not receive its response.

For operations that must safely tolerate retries, APIs may accept an idempotency key and remember the result associated with it. This requires careful server-side storage; merely adding a header does not make an operation idempotent.

## Connect methods to FastAPI

FastAPI provides a decorator for each common method:

```python
@app.get("/tasks")
def list_tasks():
    return []

@app.post("/tasks")
def create_task():
    return {"id": 1, "title": "Practice routes"}

@app.put("/tasks/{task_id}")
def replace_task(task_id: int):
    return {"id": task_id, "title": "A complete replacement"}

@app.patch("/tasks/{task_id}")
def update_task(task_id: int):
    return {"id": task_id, "updated": True}

@app.delete("/tasks/{task_id}")
def delete_task(task_id: int):
    return {"id": task_id, "deleted": True}
```

These handlers return examples but do not persist data. A real DELETE endpoint may return `204 No Content` instead of a body. A create endpoint commonly returns `201 Created`. FastAPI lets you declare response status codes in the decorator, for example `@app.post("/tasks", status_code=201)`.

## PUT versus PATCH

Suppose a task has `title`, `done`, and `priority` fields. A PUT request usually sends a complete replacement representation. A PATCH request might send only `{"done": true}` and leave other fields unchanged. Clearly document which fields are required, whether omitted fields keep their old values, and how null values are handled. The request models should enforce the chosen contract.

## Exercises with solutions

### Exercise 1: Select an operation

A client only wants to view all books. Which method and path are appropriate?

**Solution:** `GET /books`.

### Exercise 2: Choose create behavior

A client submits a new comment to be stored. Which method is a conventional choice?

**Solution:** `POST /comments`, because the request asks the server to create a new comment.

### Exercise 3: Full or partial update?

A client sends every field needed to replace task 7. Which method best communicates that intent?

**Solution:** `PUT /tasks/7`. If only one field is being changed, use PATCH instead.

### Exercise 4: Spot the unsafe route

Why is `GET /delete-user/5` a poor API design?

**Solution:** It makes a read-oriented GET request perform a destructive action. Use `DELETE /users/5` and protect it with appropriate authorization.

## Coding challenge: Add a task collection interface

Implement a small in-memory API with a list route and a create route. Complete solution:

```python
from fastapi import FastAPI, status
from pydantic import BaseModel

app = FastAPI()
tasks = []

class TaskInput(BaseModel):
    title: str
    done: bool = False

@app.get("/tasks")
def list_tasks():
    return tasks

@app.post("/tasks", status_code=status.HTTP_201_CREATED)
def create_task(task: TaskInput):
    saved = {"id": len(tasks) + 1, **task.model_dump()}
    tasks.append(saved)
    return saved
```

Send a POST body such as `{"title":"Review methods"}`, then GET `/tasks`. **Expected behavior:** the POST returns a created task with `done` set to false by default, and GET returns a list containing it. This storage resets when the server restarts; a database is needed for persistence.

## Recap

Use GET to read, POST to create, PUT to replace, PATCH to partially update, and DELETE to remove. Design operations so retries and side effects behave predictably. Next, choose clear URL paths for the resources those operations act on.

## References

- [HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

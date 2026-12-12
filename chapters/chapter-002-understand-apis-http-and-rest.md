# Chapter 002: Understand APIs, HTTP, and REST

## Learning goals

After this chapter, you can describe an HTTP request and response, recognize common methods and status codes, read JSON, and design a small set of resource-oriented routes. These ideas apply to FastAPI because it handles HTTP messages for your Python functions.

## The request-response cycle

A client sends a request to a server. A request has a method, a path, optional headers, and sometimes a body. The server processes it and sends back a response with a status code, headers, and usually a body.

Example request, shown in a simplified form:

```http
GET /products/12 HTTP/1.1
Host: shop.local
Accept: application/json
```

The method is `GET`, the path is `/products/12`, and `Accept` tells the server what response format the client expects. A successful response might look like:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":12,"name":"Notebook","price":4.5}
```

`Content-Type` describes the body format. Here the body is JSON. JSON objects use quoted keys, strings use double quotes, and Boolean values are lowercase (`true` and `false`). JSON does not support Python values such as `None`; its equivalent is `null`.

## Methods describe the requested action

A method helps explain what a request intends to do:

- `GET` reads information. Example: `GET /products` lists products.
- `POST` submits data, often to create a new resource. Example: `POST /products` creates a product.
- `PUT` replaces a resource or representation. Example: `PUT /products/12` sends the complete updated product.
- `PATCH` changes only selected fields. Example: `PATCH /products/12` changes its price.
- `DELETE` asks to remove a resource. Example: `DELETE /products/12` removes product 12.

A method alone does not guarantee the server has implemented the requested behavior. The route and server code decide what happens. A good API uses methods consistently so clients can predict behavior.

A useful concept is **idempotence**: repeating the same request has the same intended final effect as sending it once. `GET` should not change stored data. Repeating a `PUT` that sets a product to the same complete values should leave that product in the same state. `DELETE` is normally designed so deleting an already deleted item does not create a second deletion. A `POST` that creates a new order may create another order each time, so it is commonly not idempotent.

## Paths describe resources

REST-style paths usually name things (resources) with nouns. A collection is plural, and one item is identified by an ID:

```text
GET    /products       list products
GET    /products/12    read product 12
POST   /products       create a product
PATCH  /products/12    update selected fields
DELETE /products/12    delete product 12
```

The same path may support different methods with different meanings. Avoid action-heavy paths such as `/getProducts` when `GET /products` already expresses the action. A nested path can express a relationship: `/orders/5/items` means the items belonging to order 5. Keep nesting useful and understandable.

## Status codes tell the result

Status codes are grouped by their first digit:

- `2xx` means the request succeeded. `200 OK` is a common successful read; `201 Created` means a resource was created; `204 No Content` means success with no response body.
- `3xx` means the client may need to follow or consider a redirect.
- `4xx` means there is a problem with the request or the client's permission. `400 Bad Request` is a general invalid request; `401 Unauthorized` means valid authentication is missing; `403 Forbidden` means the client is not allowed; `404 Not Found` means the resource does not exist; `422 Unprocessable Content` is often used for structurally invalid data.
- `5xx` means the server failed while handling a request. `500 Internal Server Error` is a general server failure; `503 Service Unavailable` can mean the service is temporarily unable to handle requests.

Choose a status code that matches what actually happened. Do not return `200` for every situation and put an error message in the body; clients need a meaningful status as well.

## REST is a set of design ideas

REST encourages a clear interface around resources, standard HTTP methods, stateless requests, and representations such as JSON. “Stateless” means each request carries the information needed to understand it; the server should not rely on hidden conversational state from a previous request. A server can still store users, products, and orders in a database. Stateless requests do not mean stateless data.

JSON is common, but HTTP is not limited to JSON. A response may be plain text, an image, or a file. FastAPI can handle these formats too; JSON is simply a convenient default for many APIs.

## Try it with FastAPI

```python
from fastapi import FastAPI, status

app = FastAPI()

products = {
    12: {"id": 12, "name": "Notebook", "price": 4.5},
}

@app.get("/products")
def list_products():
    return list(products.values())

@app.get("/products/{product_id}")
def read_product(product_id: int):
    return products.get(product_id, {"error": "Product not found"})

@app.post("/products", status_code=status.HTTP_201_CREATED)
def create_product():
    return {"id": 13, "name": "Pencil", "price": 1.2}
```

This is only a learning example: the data is stored in memory, and the missing-product response should be improved to use a proper `404` error. Later chapters cover those details. The example demonstrates how HTTP methods connect to resource paths and how a creation route can declare a `201` response.

## Exercises with solutions

### Exercise 1: Choose a method

A client wants to read product 9 without changing it. Which method should it use?

**Solution:** `GET`, for example `GET /products/9`.

### Exercise 2: Interpret a response

What does `201 Created` tell the client?

**Solution:** The request succeeded and created a resource. The response may include the created resource and a location or identifier, depending on the API design.

### Exercise 3: Find the better resource path

Choose between `/deleteOrder/8` and `DELETE /orders/8`.

**Solution:** `DELETE /orders/8`. The noun path identifies the resource and the HTTP method communicates the action.

### Exercise 4: Pick an error status

A user sends a request for a product ID that does not exist. Which status is appropriate?

**Solution:** `404 Not Found`, because the requested resource cannot be found.

## Coding challenge: Design a task API

Create routes to list tasks, read one task, and create a task. The complete example uses an in-memory dictionary and returns a meaningful 404:

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI()
tasks = {1: {"id": 1, "title": "Read chapter", "done": False}}

class TaskInput(BaseModel):
    title: str

@app.get("/tasks")
def list_tasks():
    return list(tasks.values())

@app.get("/tasks/{task_id}")
def read_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    return tasks[task_id]

@app.post("/tasks", status_code=status.HTTP_201_CREATED)
def create_task(task: TaskInput):
    task_id = max(tasks, default=0) + 1
    saved = {"id": task_id, "title": task.title, "done": False}
    tasks[task_id] = saved
    return saved
```

**Why this works:** `GET` reads; `POST` creates; the path parameter selects one task; the request body is validated as `TaskInput`; a missing ID produces `404`; and a successful creation returns `201`. Restarting the process erases this sample data, which is why real applications use persistent storage.

## Recap

HTTP requests combine a method, path, headers, and sometimes a body. Responses contain a status code, headers, and sometimes a body. Resource-oriented routes and consistent status codes make an API easier for people and programs to use. The next chapter reviews the Python features used in the examples.

## References

- [FastAPI first steps](https://fastapi.tiangolo.com/tutorial/first-steps/)

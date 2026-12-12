# Chapter 001: Start Your FastAPI Learning Journey

## What you will learn

By the end of this chapter, you will know what this course builds, what FastAPI is for, how to study the chapters, and how to recognize the pieces of a small API. You do not need to know every web concept before beginning. Basic comfort with files, a terminal, and simple Python is enough; the next chapters fill in the gaps.

## What is an API?

An API is a set of agreed rules that lets one program request information or an action from another program. Imagine a library counter: a visitor asks for a book using a title, and the librarian returns the matching book or explains that it is unavailable. A web API works in a similar way, except that the request and response are messages sent over a network.

For example, a mobile app might ask a shop API for its products. The API could return data in JSON:

```json
{
  "id": 17,
  "name": "Notebook",
  "price": 4.5,
  "available": true
}
```

The mobile app can display that information without knowing how the shop stores its products internally. The API is the boundary between the client (the app making a request) and the server (the program handling it).

## What FastAPI does

FastAPI is a Python framework for building web APIs. You write Python functions for operations such as “show the welcome message” or “find product 17.” FastAPI connects those functions to HTTP requests, reads and validates incoming data, converts returned Python values into JSON, and creates API documentation from your code.

Here is a tiny application:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Welcome to the shop"}
```

Read it from top to bottom:

1. `from fastapi import FastAPI` makes the application class available.
2. `app = FastAPI()` creates this application's central object.
3. `@app.get("/")` says that a GET request for `/` should call the function below it.
4. `home()` returns a Python dictionary.
5. FastAPI turns the dictionary into a JSON response.

A request is not the same thing as a function call. A browser, phone app, or test client sends an HTTP request to the running server. The server finds the matching route and calls the function.

## A first request-and-response example

Suppose a client requests `GET /status`. The path operation can return a small status object:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/status")
def read_status():
    return {"service": "catalog", "ready": True}
```

The returned JSON is:

```json
{"service":"catalog","ready":true}
```

The Python value uses `True` with a capital letter. JSON uses lowercase `true`. FastAPI performs that conversion for you.

A second endpoint can return a list:

```python
@app.get("/topics")
def list_topics():
    return ["books", "music", "games"]
```

A third can accept a value in the URL:

```python
@app.get("/greet/{name}")
def greet(name: str):
    return {"message": f"Hello, {name}!"}
```

A request to `/greet/Mina` gives `{"message":"Hello, Mina!"}`. The `{name}` part is a path parameter. Later chapters explain its types, validation, and error cases in detail.

## The course path

The chapters are arranged so that each idea prepares you for the next:

- First, learn HTTP, REST, Python essentials, project setup, routes, parameters, and request/response data.
- Next, learn validation, errors, routers, dependencies, middleware, application lifecycle, and security.
- Then, connect databases, build CRUD behavior, organize larger applications, and write automated tests.
- Finally, study asynchronous work, production safety, performance, deployment, and a complete project.

You can look up a later chapter when you need it, but following the order is usually easier because examples build on earlier concepts.

## A good practice routine

For every example, do these four things:

1. Read the code and predict what response it will produce.
2. Type it into your own file instead of only reading it.
3. Run it and send a request to the route.
4. Change one small thing, run it again, and explain the difference in your own words.

For example, change `"Welcome to the shop"` to `"Welcome back"`. Then change the response key from `message` to `greeting`. Small edits help you see which part controls the output.

Keep a short error log while learning. Write down the error message, the cause, and the fix. A missing colon, misspelled route, or uninstalled package is a normal part of programming practice.

## Common beginner misunderstandings

- **An API is not only a database.** An API may read a database, call another service, calculate a result, or return fixed information.
- **A route and a function are related but different.** The decorator connects an HTTP method and path to a Python function.
- **Returning a dictionary does not mean the client receives Python.** The client receives a serialized response, commonly JSON.
- **A server must be running before a separate client can reach it.** Defining `app` alone does not start a network server.
- **Automatic documentation does not replace understanding.** It helps inspect and try operations, but you still need to know what inputs and outputs mean.

## Exercises with solutions

### Exercise 1: Identify the client and server

A weather app asks an API for the current temperature. Which program is the client, and which is the server?

**Solution:** The weather app is the client because it sends the request. The API application is the server because it receives the request and returns the result.

### Exercise 2: Read a route

In `@app.get("/books")`, what HTTP method and path are being connected to the function below?

**Solution:** The method is `GET`, and the path is `/books`.

### Exercise 3: Predict the response

What JSON value is produced by this function?

```python
def read_count():
    return {"count": 3, "active": False}
```

**Solution:** `{"count":3,"active":false}`. Python's `False` becomes JSON's lowercase `false`.

### Exercise 4: Find the path parameter

In the path `/orders/{order_id}/items`, which part is variable?

**Solution:** `order_id` is variable. A request such as `/orders/42/items` supplies the value `42` for it.

## Coding challenge: Build a tiny book API

Create an application with a home route and a route that returns three book titles. The solution is complete and runnable as `main.py`:

```python
from fastapi import FastAPI

app = FastAPI(title="Tiny Book API")

@app.get("/")
def home():
    return {"message": "Book API is ready"}

@app.get("/books")
def list_books():
    return [
        {"id": 1, "title": "The Green Garden"},
        {"id": 2, "title": "A Small Planet"},
        {"id": 3, "title": "Learning by Building"},
    ]
```

**Why this works:** `app` is the application object. Each decorator registers one GET route. The route functions return ordinary Python values, and FastAPI converts them into JSON responses. The book list is data returned by the API; it is not yet a database.

## Chapter recap

An API lets separate programs communicate through a defined interface. FastAPI connects HTTP methods and paths to Python functions, validates data, and converts returned values into responses. Practice by predicting, running, and modifying every example. The next chapter introduces the request and response rules used by web APIs.

## References

- [FastAPI documentation](https://fastapi.tiangolo.com/)

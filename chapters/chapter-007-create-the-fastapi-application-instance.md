# Chapter 007: Create the FastAPI Application Instance

## The application object

A FastAPI app begins by importing the `FastAPI` class and creating an instance:

```python
from fastapi import FastAPI

app = FastAPI()
```

The class is the blueprint; `app` is the application object that holds your route registrations, configuration, exception handlers, middleware, and other application behavior. The server imports this object to serve requests. The conventional variable name is `app`, but the name can differ if the server command points to the correct object.

For example, if the file is `service.py` and the instance is named `api`, the Uvicorn target would be `service:api`. The part before the colon is the Python module; the part after it is the object inside that module.

## Add useful metadata

Metadata describes the API to readers and appears in generated API documentation:

```python
from fastapi import FastAPI

app = FastAPI(
    title="Library API",
    summary="A small API for library records",
    description="Use these operations to browse and manage books.",
    version="1.0.0",
)
```

A title identifies the API. A summary gives a short description. A description can explain its purpose and conventions. A version string describes the API contract version; it is separate from the installed FastAPI package version.

You can add contact or license metadata where useful, and you can control the paths used for interactive docs and the machine-readable schema:

```python
app = FastAPI(
    title="Library API",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc",
    openapi_url="/openapi.json",
)
```

These paths are enabled by default in a normal app. Setting one to `None` disables that route. Documentation pages are helpful during development, but an application may choose different access controls or settings for production. Hiding a docs path is not a substitute for securing the API operations themselves.

## Register routes on the app

A route decorator registers a path operation with the app object:

```python
@app.get("/welcome")
def welcome():
    return {"message": "Welcome"}
```

The decorator runs when Python imports the module. It records that a GET request to `/welcome` should call `welcome`. The function normally should not be called manually to serve HTTP requests; the framework manages that request flow.

A basic root route can provide a useful response:

```python
@app.get("/")
def root():
    return {"service": "library", "api_version": "1.0.0"}
```

The version in this body is an application choice. Keep it consistent with your documented version if you expose it to clients.

## One application object, many modules

A small project may define the app and routes in one file. A larger project can define routers in other modules and attach them with `app.include_router(...)`. Create the main app once, usually in the module used by the server, then register routes, middleware, and handlers during application setup. Do not accidentally create two separate app objects and register routes on the one the server never loads.

## Exercises with solutions

### Exercise 1: Find the server target

The file is `api.py` and it defines `app = FastAPI()`. What is the Uvicorn import target?

**Solution:** `api:app`.

### Exercise 2: Distinguish versions

Does `version="2.0.0"` in `FastAPI(...)` automatically install FastAPI package version 2.0.0?

**Solution:** No. It labels the API contract metadata; package installation is controlled by the project's dependency configuration.

### Exercise 3: Set a title

Write the code to create an app titled `Garden API`.

**Solution:** `app = FastAPI(title="Garden API")`, after importing `FastAPI`.

## Coding challenge: Create a documented app shell

Build an application with a title, version, root route, and health route:

```python
from fastapi import FastAPI

app = FastAPI(
    title="Garden API",
    summary="A practice API for garden records",
    version="0.1.0",
)

@app.get("/")
def home():
    return {"message": "Garden API is ready"}

@app.get("/health")
def health():
    return {"status": "healthy"}
```

Run the server using the module and object name. **Expected behavior:** `/` returns the readiness message, `/health` returns the health value, and the docs show the title and version.

## Recap

The application instance is the central object to which routes and configuration are attached. The server imports a particular object from a particular module. Metadata helps describe the API but does not set package versions or secure endpoints. Next, study path operations in detail.

## References

- [FastAPI application](https://fastapi.tiangolo.com/tutorial/first-steps/)

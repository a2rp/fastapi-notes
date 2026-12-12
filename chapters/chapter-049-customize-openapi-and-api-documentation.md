# Chapter 049: Customize OpenAPI and API Documentation

## What the schema contains

FastAPI creates an OpenAPI description of the API from routes, parameter types, request models, response models, status codes, tags, and security declarations. The interactive docs use this schema. A good schema helps people understand which requests are valid and what responses to expect.

Add metadata while creating the app:

```python
from fastapi import FastAPI

app = FastAPI(
    title="Reading List API",
    summary="Manage personal reading lists",
    description="A practice API with routes for books and readers.",
    version="1.2.0",
)
```

Tags and response models improve organization and show the expected data structure. Use descriptions and examples to explain constraints that code alone cannot communicate. Keep examples free of real personal data or credentials.

## Customize the generated schema when necessary

For an application-specific extension, FastAPI allows a custom OpenAPI generation function. The common pattern is to call `get_openapi`, add a safe extension, and cache the schema:

```python
from fastapi import FastAPI
from fastapi.openapi.utils import get_openapi

app = FastAPI(title="Reading List API", version="1.2.0")

@app.get("/books")
def list_books():
    return []

def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema

    schema = get_openapi(
        title=app.title,
        version=app.version,
        routes=app.routes,
        description=app.description,
    )
    schema["info"]["x-release-track"] = "stable"
    app.openapi_schema = schema
    return schema

app.openapi = custom_openapi
```

The `x-` prefix is commonly used for custom OpenAPI extensions. Cache the result so it is not rebuilt on every request. If routes change dynamically, the cached schema can become stale; most applications define routes at startup and do not mutate them while serving requests.

## Document without exposing secrets

Schema descriptions and examples may be visible to API users. Never insert secret keys, private URLs, internal tokens, or sample real user records. If interactive documentation is disabled or protected, verify the generated schema endpoint and the docs page access separately. Hiding docs does not secure the actual API routes.

## Exercises with solutions

### Exercise 1: Identify the source

What information helps FastAPI generate request schemas?

**Solution:** Type annotations, Pydantic models, route metadata, parameters, and response declarations.

### Exercise 2: Why cache the schema?

Why does the custom function check `app.openapi_schema` first?

**Solution:** To reuse the schema once generated instead of rebuilding it for every schema request.

### Exercise 3: Protect examples

Should an OpenAPI example contain a real customer's access token?

**Solution:** No. Documentation can be visible to many users; use clearly fake sample values.

## Coding challenge: Add one custom schema field

Add a custom release label while preserving generated routes:

```python
from fastapi import FastAPI
from fastapi.openapi.utils import get_openapi

app = FastAPI(title="Workshop API", version="0.1.0")

@app.get("/workshops")
def list_workshops():
    return []

def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    schema = get_openapi(
        title=app.title,
        version=app.version,
        routes=app.routes,
    )
    schema["info"]["x-course"] = "beginner"
    app.openapi_schema = schema
    return schema

app.openapi = custom_openapi
```

Request the OpenAPI schema. **Expected result:** it includes the `/workshops` operation and an `x-course` field with value `beginner`. The schema is generated once and cached.

## Recap

FastAPI derives OpenAPI from your route contracts. Improve it with metadata, examples, tags, and response models. Customize the schema only for a concrete need, cache it, and never publish secrets in docs. Next, configure metadata and documentation routes.

## References

- [Extending OpenAPI](https://fastapi.tiangolo.com/how-to/extending-openapi/)

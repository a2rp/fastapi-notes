# Chapter 050: Configure Application Metadata and Docs

## Describe the API for its users

The `FastAPI` constructor accepts metadata such as title, summary, description, version, contact information, and license details. This information helps people understand the API and appears in its generated schema and docs. Keep it accurate; the API version is a version of your contract, not a package version.

```python
from fastapi import FastAPI

app = FastAPI(
    title="Community Library API",
    summary="Browse books and library branches",
    description="A learning API for catalog and branch information.",
    version="1.0.0",
    contact={"name": "API Support", "email": "support@example.test"},
)
```

Use example domains and contact values in learning notes. Do not publish a private email or internal support address unless it is intended for public use.

## Organize operations with tag metadata

Tags group route operations. You can add descriptions for those groups:

```python
openapi_tags = [
    {"name": "books", "description": "Search and manage catalog books."},
    {"name": "branches", "description": "View library branch details."},
]

app = FastAPI(openapi_tags=openapi_tags)
```

Then add `tags=["books"]` to the relevant route or router. Tag descriptions explain the group; they do not enforce permissions.

## Configure docs and schema paths

The interactive docs, alternate docs, and OpenAPI schema use configurable paths:

```python
app = FastAPI(
    docs_url="/documentation",
    redoc_url=None,
    openapi_url="/api-schema.json",
)
```

This example changes the interactive docs path, disables the alternate docs UI, and changes the schema path. Setting `docs_url=None` disables that docs interface. These settings affect documentation endpoints, not your API route security. A secret API is still secret only when its actual routes and schema are properly protected.

## Exercises with solutions

### Exercise 1: Set the API contract version

Which constructor argument sets the API's displayed version?

**Solution:** `version="..."`.

### Exercise 2: Group route documentation

Which constructor argument can define descriptions for tags?

**Solution:** `openapi_tags`.

### Exercise 3: Hide the interactive docs interface

What value disables the standard docs route?

**Solution:** `docs_url=None`. This does not disable or secure other routes automatically.

## Coding challenge: Document a course catalog API

Add metadata and tags for lessons and instructors:

```python
from fastapi import FastAPI

app = FastAPI(
    title="Course Catalog API",
    summary="Browse lessons and instructors",
    version="0.1.0",
    openapi_tags=[
        {"name": "lessons", "description": "Course lesson operations."},
        {"name": "instructors", "description": "Instructor profiles."},
    ],
)

@app.get("/lessons", tags=["lessons"])
def list_lessons():
    return []

@app.get("/instructors", tags=["instructors"])
def list_instructors():
    return []
```

**Expected result:** the docs show the title, version, and two separately described groups. The tags change documentation organization, not access control.

## Recap

Metadata communicates the API contract; tags organize routes; documentation paths control where the schema and docs are served. Keep public metadata safe and accurate, and never treat hidden docs as route security. Next, manage configuration through environment-based settings.

## References

- [Metadata and docs URLs](https://fastapi.tiangolo.com/tutorial/metadata/)

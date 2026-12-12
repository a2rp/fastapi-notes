# Chapter 033: Compose Applications with Mounts

## Router or mounted application?

An `APIRouter` groups related operations that share the main application's configuration. A mounted application is a separate ASGI application attached under a path. It can have its own routes, docs, and application configuration. Static file directories are also mounted applications.

Use a router when routes are parts of one API and should share its documentation and setup. Use a mount when an independently configured application or static file app should live under a path in the larger service.

## Mount a small sub-application

```python
from fastapi import FastAPI

main_app = FastAPI(title="Main service")
admin_app = FastAPI(title="Admin service")

@main_app.get("/")
def home():
    return {"area": "public"}

@admin_app.get("/status")
def admin_status():
    return {"area": "admin", "ready": True}

main_app.mount("/admin", admin_app)
```

The public route is `/`. The mounted route is `/admin/status`. Since `admin_app` is a separate FastAPI application, its documentation and OpenAPI schema are separate as well; its docs path is served within the mounted prefix. Test the exact paths after mounting.

## Mount static files

A static directory can be mounted in the same way:

```python
from fastapi.staticfiles import StaticFiles

main_app.mount("/assets", StaticFiles(directory="assets"), name="assets")
```

The files in `assets/` become publicly available under `/assets`. Check the directory contents carefully: mounting it does not add authentication automatically.

## Be careful with application scope

Middleware and exception handlers added to a parent app and a mounted child may have different scope depending on how ASGI middleware is configured. Do not assume that every parent setting automatically applies inside every sub-application. Test authentication, CORS, error handling, and request logging on mounted paths. If the routes only need organization, use an `APIRouter` instead; it is usually simpler.

## Exercises with solutions

### Exercise 1: Compute the mounted route

A sub-app defines `/status` and is mounted at `/tools`. What is its public path?

**Solution:** `/tools/status`.

### Exercise 2: Choose a router or mount

You want to group book routes in the same API and same docs. Which should you use?

**Solution:** `APIRouter`.

### Exercise 3: Check static access

Does mounting a folder under `/assets` make its contents private?

**Solution:** No. Mounted static files are normally publicly served unless access control is deliberately added around them.

## Coding challenge: Mount a health sub-app

Create a small health application under `/internal`:

```python
from fastapi import FastAPI

app = FastAPI()
health_app = FastAPI()

@health_app.get("/health")
def health():
    return {"status": "healthy"}

app.mount("/internal", health_app)
```

Run the main app and request `/internal/health`. **Expected response:** `{"status":"healthy"}`. Confirm that requesting `/health` on the main app does not call the mounted sub-app; the prefix is part of the route.

## Recap

Routers organize operations inside one API; mounts attach separate ASGI applications or static applications under a prefix. Mounted apps have their own scope, so explicitly test shared middleware and security behavior. Next, learn dependency injection, the mechanism used to provide reusable values and services to routes.

## References

- [Sub applications](https://fastapi.tiangolo.com/advanced/sub-applications/)

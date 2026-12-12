# Chapter 006: Organize a FastAPI Project

## Why structure matters

A one-file API is easy to start. As routes, models, and database code grow, one large file becomes difficult to read and test. Splitting related code into modules gives each file a clear job. A module is a Python file that can be imported by another file.

Begin with a small layout:

```text
reading-api/
├── main.py
├── app/
│   ├── __init__.py
│   ├── routes.py
│   └── schemas.py
├── .gitignore
└── requirements.txt
```

The root `main.py` creates the application. `routes.py` contains HTTP operation functions. `schemas.py` will hold request and response models. `__init__.py` marks `app` as a package and may be empty. This is a teaching layout, not a rule that every small project must use.

## Move a route into its own module

In `app/routes.py`:

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/hello")
def hello():
    return {"message": "Hello from the routes module"}
```

In the root `main.py`:

```python
from fastapi import FastAPI
from app.routes import router

app = FastAPI(title="Reading List API")
app.include_router(router)
```

`APIRouter` collects operations before they are attached to the main app. This lets the app include a set of related routes together. A later chapter covers router prefixes, tags, and shared dependencies in more depth.

## Import paths and running the app

Run the server from the project root so Python can find the `app` package:

```powershell
fastapi dev main.py
```

If you run the command from an unrelated folder, Python may not find `app.routes`. Check the current directory and file layout before changing import statements. Keep imports consistent and prefer package imports such as `from app.routes import router` in this layout.

Avoid circular imports. A circular import occurs when module A imports module B and module B imports module A. A common prevention is to keep the application creation in `main.py`, let route modules define routers, and avoid importing `main.app` back into those route modules. Shared data models can live in a separate module imported by routes and services.

## Separate responsibilities gradually

A practical progression is:

1. Start with one `main.py` while the app has only a few routes.
2. Move related routes to router modules when the file becomes hard to scan.
3. Put request and response data models in a schemas module.
4. Move database and business rules into their own modules as those needs arise.
5. Add tests in a `tests/` directory.

Do not split every three-line function into a new file. The goal is clear responsibility and easier changes, not the maximum number of files.

## Exercises with solutions

### Exercise 1: Choose the file

Where should an operation for `/books` live in the example layout?

**Solution:** In `app/routes.py` (or, as the project grows, a more specific module such as `app/routers/books.py`).

### Exercise 2: Explain the router

Why does `main.py` call `app.include_router(router)`?

**Solution:** It registers all operations collected by that `APIRouter` with the main FastAPI application.

### Exercise 3: Diagnose a failed import

The server reports `ModuleNotFoundError: No module named 'app'`. What two basic things should you check first?

**Solution:** Confirm that the `app` folder and its files exist in the expected location, and run the server from the project root so the package can be found.

## Coding challenge: Split a status route into modules

Create `app/routes.py`:

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/status")
def status():
    return {"ready": True}
```

Create `main.py`:

```python
from fastapi import FastAPI
from app.routes import router

app = FastAPI()
app.include_router(router)
```

Create an empty `app/__init__.py`, start the app from the project root, then request `/status`. **Expected response:** `{"ready":true}`. The result confirms that the route module was imported and its router was included.

## Recap

Keep the first app small, then separate routes, schemas, and other responsibilities when there is a clear benefit. Run from the project root and avoid circular imports. The next chapter takes a closer look at the FastAPI application object itself.

## References

- [Bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

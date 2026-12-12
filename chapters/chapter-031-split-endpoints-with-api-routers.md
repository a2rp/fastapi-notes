# Chapter 031: Split Endpoints with API Routers

## Group related operations

As an API grows, keep related routes together. An `APIRouter` works like a smaller route collection that can be included in the main application. For example, book operations can live in one module and account operations in another.

Create `app/routers/books.py`:

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
def list_books():
    return [{"id": 1, "title": "River Glass"}]

@router.get("/{book_id}")
def read_book(book_id: int):
    return {"id": book_id, "title": "Selected book"}
```

Include this router in `main.py`:

```python
from fastapi import FastAPI
from app.routers.books import router as books_router

app = FastAPI()
app.include_router(books_router, prefix="/books", tags=["books"])
```

The first route becomes `GET /books/`, and the second becomes `GET /books/{book_id}`. The prefix avoids repeating `/books` on every operation. Tags group the operations in generated docs.

## Router modules should not own the main app

A router is not a second `FastAPI()` instance. It collects operations and setup that the main application later includes. Keep application creation in one clear place. If you import the app into router modules and import those routers back into the app, you can create circular imports.

An application can include multiple routers:

```python
app.include_router(books_router, prefix="/books", tags=["books"])
app.include_router(users_router, prefix="/users", tags=["users"])
```

Use modules to organize by domain or feature. A `routers/` folder is a common choice, but small projects do not need excessive nesting.

## Shared route configuration

`include_router` can apply shared configuration such as a prefix, tags, response metadata, and dependencies. Some options are introduced in following chapters. A router helps organize routes; it does not automatically enforce authorization or validate access to stored records.

## Exercises with solutions

### Exercise 1: Predict a full path

A router defines `@router.get("/{book_id}")` and is included with prefix `/books`. What is the full route?

**Solution:** `GET /books/{book_id}`.

### Exercise 2: Use a router

Does `APIRouter` replace the main `FastAPI` application object?

**Solution:** No. It groups routes; the main app includes the router.

### Exercise 3: Group routes

Where would you place operations that manage books in a medium-sized application?

**Solution:** In a books router module, such as `app/routers/books.py`, then include that router from the main app.

## Coding challenge: Add a notes router

Create a router with two operations and mount it under `/notes`:

```python
# app/routers/notes.py
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
def list_notes():
    return [{"id": 1, "title": "Start here"}]

@router.get("/{note_id}")
def read_note(note_id: int):
    return {"id": note_id, "title": "A note"}
```

```python
# main.py
from fastapi import FastAPI
from app.routers.notes import router as notes_router

app = FastAPI()
app.include_router(notes_router, prefix="/notes", tags=["notes"])
```

**Expected routes:** `/notes/` and `/notes/{note_id}`. Confirm both appear in the generated docs under the `notes` tag.

## Recap

`APIRouter` groups related operations, and the main app includes each router with shared prefixes or tags. Keep app creation centralized and avoid circular imports. Next, configure router prefixes, tags, and shared rules deliberately.

## References

- [Bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

# Chapter 062 - Connect to a Database and Manage Sessions

A database connection lets an application send commands to a database. A **session** is a short-lived workspace for those commands: it tracks changes, sends them when asked, and then releases its connection. Create a session for one request or one small unit of work; do not keep one global session open for the whole application.

This chapter uses SQLAlchemy's synchronous API with SQLite so you can run the example without a separate database server. SQLite stores data in a local file. The connection option shown below is specific to SQLite and is commonly needed when a web framework handles requests across threads.

## Install the pieces

```bash
python -m pip install fastapi uvicorn sqlalchemy
```

## Create an engine and a session factory

The **engine** manages database connections. `sessionmaker` is a factory that creates individual sessions from that engine.

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./practice.db"

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},
)
SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
)
```

The relative SQLite path creates `practice.db` in the process's current working directory. In a real deployment, use a configured database URL, keep credentials outside source control, and choose connection settings suitable for that database driver. Do not copy SQLite-only options into a PostgreSQL or MySQL URL.

## Give each request its own session

A dependency can open a session, provide it to a route, and close it even if the route raises an error. `yield` marks the value that FastAPI should inject; the `finally` block performs cleanup.

```python
# database.py (continued)
from collections.abc import Generator
from sqlalchemy.orm import Session


def get_session() -> Generator[Session, None, None]:
    session = SessionLocal()
    try:
        yield session
    finally:
        session.close()
```

Use it in a route with `Depends`:

```python
# main.py
from fastapi import Depends, FastAPI
from sqlalchemy.orm import Session

from database import get_session

app = FastAPI()


@app.get("/database-check")
def database_check(session: Session = Depends(get_session)):
    # Accessing the session does not itself create a table or save data.
    return {"session_open": session.is_active}
```

A synchronous SQLAlchemy `Session` belongs with a normal `def` route. FastAPI runs synchronous route work in its thread pool. Do not call synchronous database operations from an `async def` route if they would block the event loop. An async database driver and SQLAlchemy `AsyncSession` use a different setup, covered later.

## Add and commit data

A session tracks objects. `add()` stages an object; `commit()` asks the database to save the transaction; `refresh()` reads generated values, such as an auto-generated ID, back onto the object.

This small standalone example creates its own table so it can be run directly:

```python
# session_demo.py
from sqlalchemy import String, create_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column

engine = create_engine(
    "sqlite:///./practice.db",
    connect_args={"check_same_thread": False},
)


class Base(DeclarativeBase):
    pass


class Note(Base):
    __tablename__ = "notes"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(120))


Base.metadata.create_all(engine)

with Session(engine) as session:
    note = Note(title="Learn sessions")
    session.add(note)
    session.commit()
    session.refresh(note)
    print(note.id, note.title)
```

Run `python session_demo.py`. `Base.metadata.create_all()` is useful for a small practice example. For ongoing schema changes in an application, use migrations rather than expecting `create_all()` to update existing tables.

## Roll back failed work

A transaction groups related database changes. If a database operation fails, roll back before reusing the session. A safe route pattern is to catch a database exception, roll back, and return an appropriate HTTP error without exposing internal details.

```python
from fastapi import HTTPException
from sqlalchemy.exc import IntegrityError

try:
    session.add(new_note)
    session.commit()
    session.refresh(new_note)
except IntegrityError:
    session.rollback()
    raise HTTPException(status_code=409, detail="A database constraint was not satisfied")
```

Avoid committing after every individual field change when several changes must succeed or fail together. Commit once the complete unit of work is ready.

## Exercises with answers

1. **What is the engine's job?**  
   **Answer:** It manages the database's connectivity and provides connections to sessions.

2. **Why does `get_session()` use `finally`?**  
   **Answer:** Cleanup runs after normal completion and after an exception, so the session is closed either way.

3. **Does `session.add(item)` permanently save the item?**  
   **Answer:** No. It stages the item in the session. `session.commit()` persists the transaction.

4. **What should the code do after a failed commit?**  
   **Answer:** Call `session.rollback()` before attempting more work with that session.

5. **Can the shown `check_same_thread` option be used with every database?**  
   **Answer:** No. It is an SQLite-specific connection option.

## Coding challenge: a session dependency

Write a dependency that creates one `SessionLocal` session, yields it, and always closes it. Then use it in a `/notes/count` route that returns how many `Note` rows exist.

**Solution:**

```python
from collections.abc import Generator
from fastapi import Depends, FastAPI
from sqlalchemy import func, select
from sqlalchemy.orm import Session

from database import SessionLocal
from models import Note

app = FastAPI()


def get_session() -> Generator[Session, None, None]:
    session = SessionLocal()
    try:
        yield session
    finally:
        session.close()


@app.get("/notes/count")
def count_notes(session: Session = Depends(get_session)):
    total = session.scalar(select(func.count()).select_from(Note)) or 0
    return {"count": total}
```

**Expected behavior:** With three rows in `notes`, `GET /notes/count` returns `{"count": 3}`. With an empty table, it returns `{"count": 0}`. This example assumes the `Note` model and table have already been defined and created.

## Recap

- The engine manages database connectivity; a session handles one unit of work.
- Create and close a session for each request through a `yield` dependency.
- `add()` stages changes, `commit()` persists them, and `rollback()` cancels a failed transaction.
- Keep credentials in configuration and match sync or async routes to the database API you use.

## References

- [SQLAlchemy session basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)

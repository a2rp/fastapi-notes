# Chapter 070 - Use Async Database Access Carefully

An asynchronous database driver can let an application wait for database I/O without blocking the event loop. Async database access is useful when the whole path is async and the chosen driver supports it. It does not automatically make every endpoint faster, and it should not be mixed casually with a synchronous session.

This example uses SQLAlchemy's async API with SQLite through `aiosqlite` for local practice. A PostgreSQL deployment would use an async PostgreSQL driver and its matching URL.

## Install an async SQLite driver

```bash
python -m pip install sqlalchemy aiosqlite
```

## Create an async engine and session factory

```python
# async_database.py
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)

DATABASE_URL = "sqlite+aiosqlite:///./practice_async.db"

engine = create_async_engine(DATABASE_URL, echo=False)
AsyncSessionLocal = async_sessionmaker(
    engine,
    expire_on_commit=False,
)


async def get_async_session():
    async with AsyncSessionLocal() as session:
        yield session
```

The `async with` block closes the session when dependency use is finished. For clearer typing in a real project, annotate the dependency as an async generator of `AsyncSession`.

## Query with `await`

```python
from fastapi import Depends, FastAPI
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from async_database import get_async_session
from models import Task

app = FastAPI()


@app.get("/tasks")
async def list_tasks(session: AsyncSession = Depends(get_async_session)):
    result = await session.scalars(select(Task).order_by(Task.id))
    return result.all()
```

Async database calls must be awaited. An `AsyncSession` is not a drop-in replacement for `Session`: methods, transaction usage, and relationship loading differ. In particular, unexpected lazy relationship access can attempt I/O at a surprising point. Prefer explicit eager loading and response schemas.

## Add and commit asynchronously

```python
@app.post("/tasks")
async def create_task(data: TaskCreate, session: AsyncSession = Depends(get_async_session)):
    task = Task(title=data.title, description=data.description)
    session.add(task)
    await session.commit()
    await session.refresh(task)
    return task
```

For multiple related writes, use an async transaction context:

```python
async with session.begin():
    session.add(first_record)
    session.add(second_record)
```

Use one `AsyncSession` per concurrent task/request. Do not share a single session across simultaneous coroutines; its unit-of-work state is mutable and not designed for concurrent use.

## Manage the engine lifetime

An async engine owns a connection pool. Dispose it when the application shuts down. FastAPI lifespan is a good place for application-wide setup and cleanup.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from async_database import engine


@asynccontextmanager
async def lifespan(app: FastAPI):
    yield
    await engine.dispose()


app = FastAPI(lifespan=lifespan)
```

In a modular app, combine this cleanup with the app's other lifespan work rather than creating multiple competing lifespan functions.

## Exercises with answers

1. **What does `await session.scalars(...)` do?**  
   **Answer:** It asynchronously executes the query and returns a scalar result object.

2. **Can one `AsyncSession` be shared by concurrent requests?**  
   **Answer:** No. Create a separate session for each request or concurrent unit of work.

3. **Does an async endpoint make synchronous database calls non-blocking?**  
   **Answer:** No. Synchronous I/O inside `async def` can block the event loop.

4. **What should happen to the engine pool at application shutdown?**  
   **Answer:** Dispose the async engine with `await engine.dispose()`.

## Coding challenge: asynchronously count tasks

Create an async endpoint that returns the number of task rows using `AsyncSession`.

**Solution:**

```python
from sqlalchemy import func, select


@app.get("/tasks/count")
async def count_tasks(session: AsyncSession = Depends(get_async_session)):
    total = await session.scalar(select(func.count()).select_from(Task))
    return {"count": total or 0}
```

**Expected behavior:** The endpoint returns `{"count": 0}` for an empty table and a positive count when rows exist. It performs database I/O asynchronously through the configured async driver.

## Recap

- Use an async database driver and `AsyncSession` throughout the async path.
- Await async database operations and do not share sessions concurrently.
- Prefer explicit relationship loading to avoid surprise I/O.
- Dispose the engine pool during application shutdown.

## References

- [SQLAlchemy asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

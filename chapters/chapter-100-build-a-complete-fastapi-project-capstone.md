# Chapter 100 - Build a Complete FastAPI Project Capstone

This capstone combines routing, Pydantic schemas, SQLAlchemy, dependency injection, error handling, pagination, and endpoint tests. We will build a small task API that can create, list, read, update, and delete tasks.

The example uses SQLite and SQLAlchemy 2.x. It is designed to be easy to run locally; a production project should move modules into separate files, use migrations, externalize configuration, and add authentication and operational controls.

## Install and create the project

```bash
python -m pip install fastapi uvicorn sqlalchemy pytest httpx
```

Create `main.py`:

```python
from collections.abc import Generator
from fastapi import Depends, FastAPI, HTTPException, Query, Response, status
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy import String, Text, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, sessionmaker


DATABASE_URL = "sqlite:///./capstone.db"
engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},
)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)


class Base(DeclarativeBase):
    pass


class Task(Base):
    __tablename__ = "tasks"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(120), nullable=False)
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
    is_done: Mapped[bool] = mapped_column(default=False, nullable=False)


class TaskCreate(BaseModel):
    title: str = Field(min_length=1, max_length=120)
    description: str | None = None


class TaskUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=120)
    description: str | None = None
    is_done: bool | None = None


class TaskRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    title: str
    description: str | None
    is_done: bool


Base.metadata.create_all(bind=engine)
app = FastAPI(title="Task Practice API", version="1.0.0")


def get_session() -> Generator[Session, None, None]:
    with SessionLocal() as session:
        yield session


def require_task(session: Session, task_id: int) -> Task:
    task = session.get(Task, task_id)
    if task is None:
        raise HTTPException(status_code=404, detail="Task not found")
    return task


@app.post("/tasks", response_model=TaskRead, status_code=status.HTTP_201_CREATED)
def create_task(data: TaskCreate, session: Session = Depends(get_session)):
    task = Task(title=data.title.strip(), description=data.description)
    if not task.title:
        raise HTTPException(status_code=422, detail="Title cannot be blank")
    session.add(task)
    session.commit()
    session.refresh(task)
    return task


@app.get("/tasks", response_model=list[TaskRead])
def list_tasks(
    limit: int = Query(default=20, ge=1, le=100),
    offset: int = Query(default=0, ge=0),
    done: bool | None = None,
    session: Session = Depends(get_session),
):
    statement = select(Task)
    if done is not None:
        statement = statement.where(Task.is_done.is_(done))
    statement = statement.order_by(Task.id).limit(limit).offset(offset)
    return session.scalars(statement).all()


@app.get("/tasks/{task_id}", response_model=TaskRead)
def read_task(task_id: int, session: Session = Depends(get_session)):
    return require_task(session, task_id)


@app.patch("/tasks/{task_id}", response_model=TaskRead)
def update_task(
    task_id: int,
    data: TaskUpdate,
    session: Session = Depends(get_session),
):
    task = require_task(session, task_id)
    changes = data.model_dump(exclude_unset=True)
    if "title" in changes:
        if changes["title"] is None or not changes["title"].strip():
            raise HTTPException(status_code=422, detail="Title cannot be blank")
        changes["title"] = changes["title"].strip()
    for field, value in changes.items():
        setattr(task, field, value)
    session.commit()
    session.refresh(task)
    return task


@app.delete("/tasks/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int, session: Session = Depends(get_session)):
    task = require_task(session, task_id)
    session.delete(task)
    session.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Start the app:

```bash
python -m uvicorn main:app --reload
```

## Try the API

Create a task:

```bash
curl -X POST http://127.0.0.1:8000/tasks -H "Content-Type: application/json" -d "{\"title\":\"Read the API notes\",\"description\":\"Practice CRUD\"}"
```

List tasks, filter by completion, and request a later page:

```text
GET /tasks
GET /tasks?done=false
GET /tasks?limit=10&offset=10
```

Read, update, and delete a task:

```text
GET    /tasks/1
PATCH  /tasks/1   JSON: {"is_done": true}
DELETE /tasks/1
```

The database file is created in the current working directory. This learning example uses `create_all()` for convenience. Use versioned migrations for an evolving production schema. The SQLite thread option applies only to SQLite.

## Test the capstone

Create `test_main.py`:

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)


def test_create_and_read_task():
    created = client.post("/tasks", json={"title": "Test the capstone"})
    assert created.status_code == 201
    task_id = created.json()["id"]

    fetched = client.get(f"/tasks/{task_id}")
    assert fetched.status_code == 200
    assert fetched.json()["title"] == "Test the capstone"


def test_invalid_title_is_rejected():
    response = client.post("/tasks", json={"title": ""})
    assert response.status_code == 422


def test_unknown_task_is_not_found():
    response = client.get("/tasks/999999")
    assert response.status_code == 404
```

Run the tests:

```bash
python -m pytest -q
```

For a real test suite, override the database dependency with an isolated test database and clear data between tests. The simple test above uses the local capstone database and is meant to demonstrate the request flow.

## Exercises with answers

1. **Why does the create route use `TaskCreate` rather than accepting a `Task` model directly?**  
   **Answer:** The request schema defines the public fields clients may provide and avoids exposing database-only fields such as the generated ID.

2. **Why does the list route cap `limit` at 100?**  
   **Answer:** To bound query and response size and prevent a client from requesting an unreasonably large page.

3. **What does `exclude_unset=True` preserve during a partial update?**  
   **Answer:** Fields omitted by the client remain unchanged; only explicitly supplied fields are applied.

4. **Why does `require_task()` raise 404?**  
   **Answer:** It centralizes the missing-record behavior so read, update, and delete routes respond consistently.

5. **What should be used instead of `create_all()` for production schema changes?**  
   **Answer:** Reviewed, versioned database migrations.

6. **Why is a database dependency created per request?**  
   **Answer:** A session is a short-lived unit of work and should be closed after the request, including when an error occurs.

## Coding challenge: add a completion route

Add `POST /tasks/{task_id}/complete`. It should mark the task done, return its public schema, and return 404 for a missing task.

**Solution:**

```python
@app.post("/tasks/{task_id}/complete", response_model=TaskRead)
def complete_task(task_id: int, session: Session = Depends(get_session)):
    task = require_task(session, task_id)
    task.is_done = True
    session.commit()
    session.refresh(task)
    return task
```

Add a test:

```python
def test_complete_task():
    created = client.post("/tasks", json={"title": "Finish the course"})
    task_id = created.json()["id"]

    response = client.post(f"/tasks/{task_id}/complete")
    assert response.status_code == 200
    assert response.json()["is_done"] is True
```

**Expected behavior:** An existing task is saved with `is_done` set to true. Repeating the operation leaves it true, so it is safe to retry. An unknown ID returns the same 404 contract as the other task routes.

## Capstone review checklist

- [ ] Request and response schemas are separate from the database model.
- [ ] Database sessions close after each request.
- [ ] List results have deterministic ordering and bounded pagination.
- [ ] Missing records return a consistent 404 response.
- [ ] Updates change only fields the caller supplied.
- [ ] Tests cover a success case and important error cases.
- [ ] Production configuration, migrations, authentication, and deployment controls are planned before release.

## Recap

You built a small API that validates input, stores tasks, returns a controlled response shape, pages results, and handles missing records. You also exercised it with tests. The same building blocks—routes, schemas, dependencies, database sessions, and tests—form the foundation of larger FastAPI services.

## References

- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)

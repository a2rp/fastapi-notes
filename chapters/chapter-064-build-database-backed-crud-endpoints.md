# Chapter 064 - Build Database-Backed CRUD Endpoints

CRUD means **Create, Read, Update, Delete**. These are the common actions an API performs on stored records. A database-backed endpoint validates incoming data, uses a session to query or change rows, and returns a clear response.

This example assumes Chapter 062's `get_session()` dependency and Chapter 063's SQLAlchemy `Task` model exist. It uses Pydantic schemas to keep the public JSON contract separate from the database model.

## Define request and response schemas

A request schema controls what a client may send. The output schema controls what the API returns. Never accept an arbitrary database object from a client as your update contract.

```python
# schemas.py
from pydantic import BaseModel, ConfigDict, Field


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
```

`from_attributes=True` lets Pydantic read values from a SQLAlchemy object. `model_dump(exclude_unset=True)` later lets a partial update change only fields the caller actually included.

## Create and list records

```python
# routes.py
from fastapi import APIRouter, Depends, HTTPException, Response, status
from sqlalchemy import select
from sqlalchemy.orm import Session

from database import get_session
from models import Task
from schemas import TaskCreate, TaskRead, TaskUpdate

router = APIRouter(prefix="/tasks", tags=["tasks"])


@router.post("", response_model=TaskRead, status_code=status.HTTP_201_CREATED)
def create_task(data: TaskCreate, session: Session = Depends(get_session)):
    task = Task(title=data.title, description=data.description)
    session.add(task)
    session.commit()
    session.refresh(task)
    return task


@router.get("", response_model=list[TaskRead])
def list_tasks(session: Session = Depends(get_session)):
    return session.scalars(select(Task).order_by(Task.id)).all()
```

The create route returns `201 Created`, because it made a new resource. The list route returns an empty array when there are no tasks, not an error.

## Read one, update, and delete

```python

def find_task(session: Session, task_id: int) -> Task:
    task = session.get(Task, task_id)
    if task is None:
        raise HTTPException(status_code=404, detail="Task not found")
    return task


@router.get("/{task_id}", response_model=TaskRead)
def read_task(task_id: int, session: Session = Depends(get_session)):
    return find_task(session, task_id)


@router.patch("/{task_id}", response_model=TaskRead)
def update_task(
    task_id: int,
    data: TaskUpdate,
    session: Session = Depends(get_session),
):
    task = find_task(session, task_id)
    changes = data.model_dump(exclude_unset=True)
    for field, value in changes.items():
        setattr(task, field, value)
    session.commit()
    session.refresh(task)
    return task


@router.delete("/{task_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_task(task_id: int, session: Session = Depends(get_session)):
    task = find_task(session, task_id)
    session.delete(task)
    session.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Connect the router once in `main.py`:

```python
from fastapi import FastAPI
from routes import router as tasks_router

app = FastAPI()
app.include_router(tasks_router)
```

For `PATCH`, `exclude_unset=True` matters. A missing field means “leave it unchanged”; an explicitly supplied `null` can mean “clear this optional field.” Decide whether `null` is allowed for each field and validate accordingly.

## Exercise with answer

**Exercise:** Which status code should a successful create normally return? What should reading an unknown task return?

**Answer:** A create commonly returns `201 Created`. A read for an unknown ID should return `404 Not Found` with a safe, useful detail message.

## Coding challenge: complete the task API

Add a route that marks a task complete. It should return 404 if the task does not exist, save the change, and return the updated task.

**Solution:**

```python
@router.post("/{task_id}/complete", response_model=TaskRead)
def complete_task(task_id: int, session: Session = Depends(get_session)):
    task = find_task(session, task_id)
    task.is_done = True
    session.commit()
    session.refresh(task)
    return task
```

**Expected behavior:** Posting to `/tasks/3/complete` sets task 3's `is_done` to true and returns its JSON representation. If ID 3 is absent, the route returns 404.

## Recap

- Keep request and response schemas separate from database models.
- Use `201` for creation and `404` when a requested record is absent.
- Use `exclude_unset=True` to distinguish omitted patch fields from provided fields.
- Commit changes, refresh generated values, and return only the public response fields.

## References

- [SQLAlchemy ORM tutorial](https://docs.sqlalchemy.org/en/20/tutorial/orm_data_manipulation.html)

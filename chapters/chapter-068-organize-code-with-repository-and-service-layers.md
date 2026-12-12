# Chapter 068 - Organize Code with Repository and Service Layers

As an API grows, putting HTTP handling, validation, business rules, and SQL queries in one route becomes hard to read and test. A layered structure gives each part a clear job:

- **Route:** reads HTTP inputs and chooses status codes.
- **Service:** applies a business rule or coordinates a use case.
- **Repository:** performs database queries and persistence.

These layers are a design option, not a requirement for every small app. Begin with the simplest structure that stays clear.

## Define a repository

A repository can group reusable database operations for a model.

```python
from sqlalchemy import select
from sqlalchemy.orm import Session
from models import Task


class TaskRepository:
    def __init__(self, session: Session):
        self.session = session

    def get(self, task_id: int) -> Task | None:
        return self.session.get(Task, task_id)

    def list(self) -> list[Task]:
        statement = select(Task).order_by(Task.id)
        return list(self.session.scalars(statement).all())

    def add(self, task: Task) -> Task:
        self.session.add(task)
        self.session.flush()
        return task
```

`flush()` sends pending changes within the current transaction and may populate an ID. The caller still decides whether to commit.

## Put business rules in a service

```python
from fastapi import HTTPException
from sqlalchemy.orm import Session
from models import Task
from repositories import TaskRepository


class TaskService:
    def __init__(self, session: Session):
        self.session = session
        self.tasks = TaskRepository(session)

    def create(self, title: str, description: str | None = None) -> Task:
        clean_title = title.strip()
        if not clean_title:
            raise ValueError("Title cannot be blank")
        task = self.tasks.add(Task(title=clean_title, description=description))
        self.session.commit()
        self.session.refresh(task)
        return task

    def require(self, task_id: int) -> Task:
        task = self.tasks.get(task_id)
        if task is None:
            raise HTTPException(status_code=404, detail="Task not found")
        return task
```

For larger applications, you may prefer a domain exception from the service and translate it to HTTP in the route. The example uses HTTPException to stay approachable; keep transport-specific details out of domain services when reuse outside HTTP matters.

## Keep the route thin

```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from database import get_session
from schemas import TaskCreate, TaskRead
from services import TaskService

router = APIRouter(prefix="/tasks", tags=["tasks"])


@router.post("", response_model=TaskRead, status_code=201)
def create_task(data: TaskCreate, session: Session = Depends(get_session)):
    return TaskService(session).create(data.title, data.description)
```

The route owns the HTTP request and response. The service owns the use case. The repository owns reusable query details.

## Avoid unnecessary abstraction

Do not create a generic repository with dozens of methods if direct SQLAlchemy queries are clearer. Avoid committing in multiple layers. One layer should clearly own the transaction boundary for a use case. Dependency injection can make services easier to substitute in tests, but passing a session directly is fine for a small example.

## Exercises with answers

1. **Which layer should choose an HTTP status code?**  
   **Answer:** Usually the route or an HTTP exception handler.

2. **What belongs in a service?**  
   **Answer:** A business use case, such as validating a title and coordinating the required database work.

3. **Why does the repository example use `flush()` instead of `commit()`?**  
   **Answer:** It lets the caller keep control of the transaction and combine multiple operations into one commit.

4. **Should every small application have all three layers?**  
   **Answer:** No. Add layers when they make responsibilities clearer or improve reuse and testing.

## Coding challenge: add a completion operation

Add a service method that marks a task complete and returns it. If it does not exist, raise 404. Commit only once.

**Solution:**

```python
class TaskService:
    # Keep __init__ and other methods from above.

    def complete(self, task_id: int) -> Task:
        task = self.require(task_id)
        task.is_done = True
        self.session.commit()
        self.session.refresh(task)
        return task
```

**Expected behavior:** Calling the method with an existing task saves `is_done=True`. Calling it with an unknown ID raises a 404 error. The route can simply call `TaskService(session).complete(task_id)` and return the configured response schema.

## Recap

- Routes handle HTTP, services handle use cases, and repositories group data access.
- Keep transaction ownership clear and avoid commits hidden in multiple layers.
- Use abstractions when they improve clarity, not just because a pattern exists.

## References

- [FastAPI bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

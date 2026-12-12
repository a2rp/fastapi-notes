# Chapter 069 - Add Filtering, Sorting, and Pagination

List endpoints need a way to narrow results and return manageable pages. Query parameters are a natural place for filters, sort choices, and page controls. Validate these values instead of inserting raw client text into SQL.

## Add safe filters and bounded paging

```python
from fastapi import APIRouter, Depends, Query
from sqlalchemy import select
from sqlalchemy.orm import Session
from database import get_session
from models import Task
from schemas import TaskRead

router = APIRouter(prefix="/tasks", tags=["tasks"])


@router.get("", response_model=list[TaskRead])
def list_tasks(
    done: bool | None = None,
    limit: int = Query(default=20, ge=1, le=100),
    offset: int = Query(default=0, ge=0),
    session: Session = Depends(get_session),
):
    statement = select(Task)
    if done is not None:
        statement = statement.where(Task.is_done.is_(done))
    statement = statement.order_by(Task.id).limit(limit).offset(offset)
    return session.scalars(statement).all()
```

The `done` filter can be omitted. `limit` and `offset` are bounded so a caller cannot ask for an enormous response or a negative page. Results have a stable `ORDER BY`; without ordering, records may shift unpredictably between pages.

Example requests:

```text
GET /tasks?done=false
GET /tasks?limit=10&offset=20
GET /tasks?done=true&limit=5&offset=0
```

## Allow only known sort fields

Never pass an arbitrary client string to `getattr()` or use it to build raw SQL. Map a small, documented set of names to model columns.

```python
from fastapi import Query
from sqlalchemy import asc, desc

SORT_COLUMNS = {
    "id": Task.id,
    "title": Task.title,
}


@router.get("/sorted", response_model=list[TaskRead])
def sorted_tasks(
    sort: str = Query(default="id", pattern="^(id|title)$"),
    direction: str = Query(default="asc", pattern="^(asc|desc)$"),
    session: Session = Depends(get_session),
):
    column = SORT_COLUMNS[sort]
    ordering = asc(column) if direction == "asc" else desc(column)
    statement = select(Task).order_by(ordering, Task.id).limit(100)
    return session.scalars(statement).all()
```

The second ordering by ID breaks ties consistently when titles match. For production, consider whether the API should combine filter, sorting, and paging in one route; the mapping pattern remains the same.

## Offset pagination and cursor pagination

Offset pagination is simple and works well for small or moderate datasets. Large offsets can become expensive, and rows inserted between page requests can cause duplicates or skips. Cursor pagination uses a stable position, such as the last seen ID, and is often better for large, changing datasets.

A simple cursor query for increasing IDs:

```python
statement = (
    select(Task)
    .where(Task.id > after_id)
    .order_by(Task.id)
    .limit(limit)
)
```

Validate and encode cursors carefully. Do not assume a cursor provided by a client is trusted or correctly formed.

## Exercises with answers

1. **Why cap the page size?**  
   **Answer:** To limit response size, database work, memory use, and abuse potential.

2. **Why should paginated queries use deterministic ordering?**  
   **Answer:** Stable ordering makes page boundaries repeatable and reduces unexpected duplicates or omissions.

3. **Can the API accept any sort column name from the caller?**  
   **Answer:** No. Validate against an allowlist and map approved names to known columns.

4. **When might cursor pagination be a better choice than offset?**  
   **Answer:** For very large or frequently changing datasets, especially when deep offsets are costly.

## Coding challenge: filter by search text

Add an optional `q` parameter that searches task titles for a substring, without assembling SQL from raw text.

**Solution:**

```python
from sqlalchemy import select


def search_tasks(session: Session, q: str | None, limit: int = 20):
    statement = select(Task)
    if q:
        statement = statement.where(Task.title.ilike(f"%{q}%"))
    statement = statement.order_by(Task.id).limit(min(max(limit, 1), 100))
    return session.scalars(statement).all()
```

**Expected behavior:** A search for `read` returns titles containing that text regardless of case on databases whose `ILIKE` behavior supports it. SQLAlchemy binds the search value as a parameter. For literal substring matching, be aware that `%` and `_` have wildcard meaning in SQL patterns; escape them if the product requires literal matching.

## Recap

- Validate filters and cap list sizes.
- Use stable ordering for repeatable pagination.
- Map sort choices through an allowlist, never raw SQL text.
- Consider cursor pagination when offset paging becomes inefficient or unstable.

## References

- [FastAPI query parameters](https://fastapi.tiangolo.com/tutorial/query-params/)

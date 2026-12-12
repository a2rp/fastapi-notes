# Chapter 075 - Test Database-Backed Endpoints

A database-backed test should use a database that is separate from development and production. Tests should start from known data and clean up afterward. For a small synchronous SQLite test suite, an in-memory database can be convenient.

## Build a test engine

```python
# tests/conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.database import get_session
from app.main import app
from app.models import Base
from fastapi.testclient import TestClient


@pytest.fixture
def client():
    test_engine = create_engine(
        "sqlite://",
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
    TestSessionLocal = sessionmaker(
        bind=test_engine,
        autoflush=False,
        autocommit=False,
    )
    Base.metadata.create_all(bind=test_engine)

    def override_get_session():
        with TestSessionLocal() as session:
            yield session

    app.dependency_overrides[get_session] = override_get_session
    try:
        with TestClient(app) as test_client:
            yield test_client
    finally:
        app.dependency_overrides.pop(get_session, None)
        Base.metadata.drop_all(bind=test_engine)
        test_engine.dispose()
```

`StaticPool` keeps the in-memory SQLite database available across connections used by the test client. This is a test setup choice, not a general production database configuration. Import every model before `create_all()` so the metadata contains all tables.

## Test a full database flow

```python
def test_create_then_list_tasks(client):
    created = client.post("/tasks", json={"title": "Review tests"})
    assert created.status_code == 201
    assert created.json()["title"] == "Review tests"

    listed = client.get("/tasks")
    assert listed.status_code == 200
    assert len(listed.json()) == 1
    assert listed.json()[0]["title"] == "Review tests"
```

This checks observable behavior across the route and database. The fixture's temporary database is removed after the test, so each test begins with a clean schema.

## Seed test records deliberately

If a test needs existing data, seed it through a session fixture or the same HTTP API. Direct session setup is often faster and makes the scenario clear. Avoid relying on records left behind by another test.

```python
@pytest.fixture
def seeded_task():
    with TestSessionLocal() as session:
        task = Task(title="Existing task")
        session.add(task)
        session.commit()
        session.refresh(task)
        yield task.id
```

In a real fixture, make `TestSessionLocal` available as its own fixture and ensure seed cleanup follows the selected database isolation strategy. Avoid using a production database URL in automated tests.

## Database differences matter

SQLite is not identical to PostgreSQL, MySQL, or another production database. Constraints, SQL features, locking, and type behavior can differ. Run a smaller integration suite against the actual database engine when those differences matter, especially before a production migration.

## Exercises with answers

1. **Why use an isolated test database?**  
   **Answer:** To prevent tests from changing real or developer data and to make test results repeatable.

2. **What does `StaticPool` help with in this SQLite example?**  
   **Answer:** It keeps the same in-memory SQLite connection available across the test client's connections and threads.

3. **Should all tests use production credentials?**  
   **Answer:** No. Tests should use an isolated database and test-only configuration.

4. **Why might an SQLite-only test miss a production database bug?**  
   **Answer:** Database engines can differ in SQL features, constraints, locking, and type behavior.

## Coding challenge: test a missing record

Write a database-backed test that requests an unknown task and checks for 404.

**Solution:**

```python
def test_unknown_task_returns_404(client):
    response = client.get("/tasks/987654")
    assert response.status_code == 404
    assert response.json() == {"detail": "Task not found"}
```

**Expected behavior:** The clean test database contains no task with that ID, so the route returns the documented not-found response. The test's result is independent of previous runs.

## Recap

- Use a test-only database and reset it predictably.
- Override the app's real session dependency with a test session.
- Verify database behavior through HTTP endpoints.
- Add integration checks against the production database engine when engine differences matter.

## References

- [SQLAlchemy session basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)

# Chapter 074 - Use Fixtures and Override Dependencies in Tests

A pytest **fixture** prepares reusable test setup and cleans it up afterward. FastAPI dependency overrides let a test replace a real dependency, such as the production database session or current-user provider, with a controlled test version.

## Create a reusable client fixture

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from app.main import app


@pytest.fixture
def client():
    with TestClient(app) as test_client:
        yield test_client
```

The `yield` separates setup from teardown. After a test finishes, pytest resumes the fixture and leaves the `TestClient` context, which runs app shutdown behavior.

Use the fixture by naming it as a test parameter:

```python
def test_health(client):
    response = client.get("/health")
    assert response.status_code == 200
```

## Override a dependency safely

Suppose the application uses a dependency to retrieve a current user:

```python
# app/auth.py
from fastapi import Depends, HTTPException


def get_current_user():
    raise HTTPException(status_code=401, detail="Not authenticated")
```

A test can replace that callable:

```python
# tests/test_profile.py
from app.auth import get_current_user
from app.main import app


def fake_user():
    return {"id": 7, "name": "Test User"}


def test_profile_for_user(client):
    app.dependency_overrides[get_current_user] = fake_user
    try:
        response = client.get("/profile")
    finally:
        app.dependency_overrides.clear()

    assert response.status_code == 200
    assert response.json()["id"] == 7
```

Always clear overrides, even if the request raises an error. Otherwise one test can change what another test sees. A fixture can make cleanup automatic:

```python
import pytest
from app.main import app


@pytest.fixture(autouse=True)
def clear_dependency_overrides():
    app.dependency_overrides.clear()
    yield
    app.dependency_overrides.clear()
```

For a larger suite, avoid an autouse fixture if some tests intentionally need overrides to persist through multiple app setups. Prefer a dedicated fixture that installs and removes the exact override.

## Override a database dependency

Provide a test database session through the same dependency callable that routes use. The details depend on your database setup, but the core pattern is:

```python
def override_get_session():
    with TestSessionLocal() as session:
        yield session

app.dependency_overrides[get_session] = override_get_session
```

The override key must be the exact dependency function referenced by `Depends(get_session)`. Use an isolated database and clean it between tests so test data cannot leak into development or production.

## Exercises with answers

1. **What does the fixture's `yield` do?**  
   **Answer:** It provides the prepared value to the test and lets the fixture run cleanup after the test completes.

2. **What is `app.dependency_overrides` for?**  
   **Answer:** It maps a dependency callable to a replacement callable for testing.

3. **Why clear overrides after each test?**  
   **Answer:** To stop one test's replacement from affecting other tests.

4. **What must the dictionary key match?**  
   **Answer:** The exact dependency function used in the route's `Depends(...)` declaration.

## Coding challenge: create a logged-in client fixture

Create a fixture that provides a client where `get_current_user` returns user ID 42, then clears the override after the test.

**Solution:**

```python
import pytest
from fastapi.testclient import TestClient
from app.auth import get_current_user
from app.main import app


def fake_user():
    return {"id": 42, "name": "Test User"}


@pytest.fixture
def logged_in_client():
    app.dependency_overrides[get_current_user] = fake_user
    try:
        with TestClient(app) as test_client:
            yield test_client
    finally:
        app.dependency_overrides.pop(get_current_user, None)
```

**Expected behavior:** Any route that depends on `get_current_user` sees the test user. After the fixture completes, the production dependency is restored for other tests.

## Recap

- Fixtures share repeatable setup and guarantee teardown.
- Dependency overrides replace a real dependency at the application boundary.
- Clean overrides even when tests fail.
- Point tests at isolated databases and reset their state predictably.

## References

- [Testing dependencies](https://fastapi.tiangolo.com/advanced/testing-dependencies/)

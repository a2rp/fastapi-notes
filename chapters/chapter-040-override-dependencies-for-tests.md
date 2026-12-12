# Chapter 040: Override Dependencies for Tests

## Replace a real dependency during a test

A route may depend on a database, authentication provider, or external service. Unit tests should not need a live production database or real user credentials. FastAPI lets tests replace a dependency with a controlled function using `app.dependency_overrides`.

```python
from fastapi import Depends, FastAPI
from fastapi.testclient import TestClient

app = FastAPI()

def get_current_user():
    raise RuntimeError("Real identity provider should not run in this test")

@app.get("/me")
def me(user: dict = Depends(get_current_user)):
    return user


def fake_user():
    return {"username": "test-reader"}

app.dependency_overrides[get_current_user] = fake_user
client = TestClient(app)
response = client.get("/me")
assert response.status_code == 200
assert response.json() == {"username": "test-reader"}
```

The dictionary key is the original dependency callable, and its value is the override callable. FastAPI uses the override instead of calling the original dependency while the override is active.

## Always clean up overrides

Overrides change application behavior. If they are left in place, later tests may accidentally use fake data. Reset them after the test:

```python
try:
    app.dependency_overrides[get_current_user] = fake_user
    response = client.get("/me")
finally:
    app.dependency_overrides.clear()
```

In a larger test suite, use fixtures to set and clear overrides around each test or app instance. Avoid sharing a mutable app across parallel tests if each test modifies its overrides.

## Override external resources

The same technique can replace a database-session dependency with an in-memory test database, or replace a costly external client with a fake. Keep the fake's return shape compatible with what the route expects. If the fake behaves differently from the real dependency in important ways, add integration tests for the real integration too.

## Exercises with solutions

### Exercise 1: Name the override map

Where are dependency overrides stored on a FastAPI application?

**Solution:** In the `app.dependency_overrides` dictionary.

### Exercise 2: Map original to fake

What does `app.dependency_overrides[real_dependency] = fake_dependency` mean?

**Solution:** When resolving `real_dependency`, FastAPI calls `fake_dependency` instead while the override is installed.

### Exercise 3: Clean up test state

Why should a test clear overrides after it finishes?

**Solution:** To prevent fake behavior from leaking into other tests.

## Coding challenge: Test a protected route without real authentication

Create a route and test it using an override:

```python
from fastapi import Depends, FastAPI
from fastapi.testclient import TestClient

app = FastAPI()

def get_user():
    return {"username": "real-user"}

@app.get("/profile")
def profile(user: dict = Depends(get_user)):
    return {"username": user["username"]}

def test_profile_uses_fake_user():
    def fake_user():
        return {"username": "test-user"}

    app.dependency_overrides[get_user] = fake_user
    try:
        with TestClient(app) as client:
            response = client.get("/profile")
        assert response.status_code == 200
        assert response.json() == {"username": "test-user"}
    finally:
        app.dependency_overrides.clear()
```

Run this test with the test runner after installing the test dependencies. **Expected result:** it passes without calling the real user provider, and the override is cleared even if an assertion fails.

## Recap

Use `app.dependency_overrides` to replace external or security dependencies in tests. Match the fake's expected return shape, scope overrides to a test, and clear them reliably. Next, add middleware to inspect or modify requests and responses across routes.

## References

- [Dependency overrides](https://fastapi.tiangolo.com/advanced/testing-dependencies/)

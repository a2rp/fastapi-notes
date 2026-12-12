# Chapter 072 - Test Endpoints with the Test Client

FastAPI's `TestClient` sends requests directly to an ASGI application and returns response objects. It helps test routes, JSON bodies, headers, cookies, redirects, and status codes without opening a network port.

## Test the main HTTP methods

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_create_item():
    response = client.post("/items", json={"name": "Pen"})
    assert response.status_code == 201
    assert response.json()["name"] == "Pen"


def test_read_item():
    response = client.get("/items/1")
    assert response.status_code == 200
    assert response.json()["id"] == 1
```

Use the `json=` argument for JSON request bodies. For form data, use `data=`; for query parameters, use `params=`. This keeps the test focused on what an HTTP client actually sends.

```python
response = client.get("/items", params={"limit": 10})
response = client.post("/login", data={"username": "sam", "password": "example"})
```

## Inspect headers and cookies

```python
def test_response_headers():
    response = client.get("/items/1")
    assert response.headers["content-type"].startswith("application/json")
```

The client keeps cookies between requests when using the same instance. To test an isolated visitor or login flow, create a fresh client for that test or clear cookies deliberately.

## Exercise the app lifespan

If your app creates resources during lifespan startup, use `TestClient` as a context manager so startup and shutdown run around the test.

```python
def test_lifespan_behavior():
    with TestClient(app) as test_client:
        response = test_client.get("/health")
        assert response.status_code == 200
```

A module-level client is convenient for simple stateless tests. For lifespan-dependent resources or app-specific state, a context-managed client is clearer. Avoid running shared stateful tests in parallel unless their state is isolated.

## Test authentication behavior

Send headers just as a client would:

```python
def test_protected_route_rejects_missing_token():
    response = client.get("/profile")
    assert response.status_code == 401


def test_protected_route_accepts_test_token():
    response = client.get(
        "/profile",
        headers={"Authorization": "Bearer test-token"},
    )
    assert response.status_code == 200
```

Use a controlled test identity and override authentication dependencies when practical. Never put a real production token in a test file or repository.

## Exercises with answers

1. **Which argument sends a JSON request body?**  
   **Answer:** `json=...`.

2. **How do you send query parameters?**  
   **Answer:** Use `params={...}`.

3. **Why use TestClient as a context manager when lifespan matters?**  
   **Answer:** Entering and leaving the context runs application startup and shutdown handlers around the test.

4. **Should tests contain a real production token?**  
   **Answer:** No. Use a safe test credential or override the authentication dependency.

## Coding challenge: test a create and read flow

Assume `POST /items` creates an item with `201`, and `GET /items/{id}` reads it. Write one test that creates an item and then reads the returned ID.

**Solution:**

```python
def test_create_then_read_item():
    created = client.post("/items", json={"name": "Desk lamp"})
    assert created.status_code == 201
    item_id = created.json()["id"]

    fetched = client.get(f"/items/{item_id}")
    assert fetched.status_code == 200
    assert fetched.json()["name"] == "Desk lamp"
```

**Expected behavior:** The test confirms the created resource has an ID and can be retrieved with the same data. If the app uses a database, isolate or reset that database so the test does not depend on a prior run.

## Recap

- Use `json`, `params`, `data`, and `headers` to model HTTP requests.
- Assert status, response data, headers, and auth behavior.
- Run lifespan with a context-managed client when the app needs startup resources.
- Keep credentials and state isolated in tests.

## References

- [TestClient](https://fastapi.tiangolo.com/tutorial/testing/)

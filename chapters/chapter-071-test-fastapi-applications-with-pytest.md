# Chapter 071 - Test FastAPI Applications with pytest

Tests check that an application behaves as expected and help catch regressions when code changes. `pytest` discovers test files and functions, runs them, and reports failures. Start with small tests for public behavior rather than tests that only repeat implementation details.

## Install and arrange a small project

```bash
python -m pip install pytest httpx
```

A simple layout:

```text
project/
├── app/
│   └── main.py
└── tests/
    └── test_health.py
```

Pytest normally discovers files named `test_*.py` or `*_test.py`, and functions whose names begin with `test_`.

## Write a first test

```python
# app/main.py
from fastapi import FastAPI

app = FastAPI()


@app.get("/health")
def health():
    return {"status": "ok"}
```

```python
# tests/test_health.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_health_returns_ok():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

Run the suite from the project root:

```bash
python -m pytest
```

`TestClient` makes requests to the ASGI application in-process. You do not need to start a separate server for each test. Assertions should check the externally visible contract: status, response body, and important headers.

## Test a failure path too

```python
from fastapi import HTTPException


@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id != 1:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"id": item_id, "name": "Notebook"}
```

```python
def test_missing_item_returns_404():
    response = client.get("/items/999")

    assert response.status_code == 404
    assert response.json() == {"detail": "Item not found"}
```

A useful suite covers both normal results and expected errors. Keep tests independent; one test should not rely on another test having run first.

## Run selected tests and read failures

```bash
python -m pytest tests/test_health.py
python -m pytest -k health
python -m pytest -v
```

A failing assertion shows expected and actual values. Fix the behavior or the expectation based on the API contract, not by weakening a test simply to make the run green.

## Exercises with answers

1. **What naming convention helps pytest find a test function?**  
   **Answer:** Give the function a name beginning with `test_`, usually in a `test_*.py` file.

2. **Does `TestClient` require a separate Uvicorn server process?**  
   **Answer:** No. It exercises the ASGI app in-process.

3. **What should a route test commonly assert?**  
   **Answer:** The HTTP status code and response contract, including JSON fields or important headers.

4. **Why should tests avoid relying on execution order?**  
   **Answer:** Independent tests are more reliable, easier to run alone, and less prone to hidden shared-state bugs.

## Coding challenge: test input validation

Create a route that accepts an integer quantity from 1 to 5 and write a test that checks a value of 0 is rejected.

**Solution:**

```python
from fastapi import FastAPI, Query

app = FastAPI()


@app.get("/quantity")
def quantity(value: int = Query(ge=1, le=5)):
    return {"value": value}
```

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_quantity_below_minimum_is_rejected():
    response = client.get("/quantity?value=0")
    assert response.status_code == 422
```

**Expected behavior:** A valid value such as 3 returns status 200 and `{"value": 3}`. A value outside the allowed range returns 422 with validation details.

## Recap

- Use pytest to discover and run tests.
- Test an ASGI app with `TestClient` without starting a server.
- Assert observable HTTP behavior for successes and failures.
- Keep tests independent and meaningful.

## References

- [FastAPI testing](https://fastapi.tiangolo.com/tutorial/testing/)

# Chapter 077 - Measure Test Coverage and Quality

Test coverage measures which parts of the code ran during a test suite. It can show untested lines or branches, but a high percentage does not prove that tests are useful. Combine coverage reports with clear assertions for important behavior.

## Run a coverage report

Install the pytest coverage plugin:

```bash
python -m pip install pytest-cov
```

Run tests and show a terminal summary:

```bash
python -m pytest --cov=app --cov-report=term-missing
```

The report shows covered and missed lines. To create an HTML report for local review:

```bash
python -m pytest --cov=app --cov-report=html
```

The HTML output is generated in a coverage directory. Avoid committing generated output unless the project specifically publishes it; add it to ignore rules when appropriate.

## Test branches and edge cases

A route may have branches for valid input, missing records, and permission failures. A test that only exercises the success path can leave important behavior untested.

```python
def test_task_not_found(client):
    response = client.get("/tasks/99999")
    assert response.status_code == 404


def test_invalid_task_title(client):
    response = client.post("/tasks", json={"title": ""})
    assert response.status_code == 422
```

Think about boundaries: empty lists, minimum and maximum values, missing authorization, database conflicts, and unexpected downstream failures. Pick cases that could change actual user-visible behavior.

## Improve quality beyond percentage

- Assert outcomes, not just that the function ran.
- Keep one main reason for each test to fail.
- Use descriptive names that tell a reader the scenario and expected behavior.
- Use parameterization for several similar boundary cases.
- Avoid tests that duplicate private implementation details unless those details are themselves a contract.
- Keep test data deterministic and isolated.

Example parameterized boundary test:

```python
import pytest


@pytest.mark.parametrize("value, expected_status", [
    (1, 200),
    (5, 200),
    (0, 422),
    (6, 422),
])
def test_quantity_boundaries(client, value, expected_status):
    response = client.get("/quantity", params={"value": value})
    assert response.status_code == expected_status
```

## Exercises with answers

1. **Does 100% line coverage guarantee a bug-free application?**  
   **Answer:** No. It only shows lines ran; assertions may not check correct outcomes, and bugs can exist in untested combinations or assumptions.

2. **What does `--cov-report=term-missing` help identify?**  
   **Answer:** It shows coverage totals and source lines that were not executed.

3. **Why test boundaries?**  
   **Answer:** Bugs often appear at the limits of valid input, such as just below the minimum or above the maximum.

4. **What makes a test assertion meaningful?**  
   **Answer:** It checks a relevant observable result, not merely that execution completed.

## Coding challenge: cover a boundary rule

A route accepts `limit` from 1 to 100. Add parameterized cases for the lower and upper valid boundary and one invalid value on each side.

**Solution:**

```python
@pytest.mark.parametrize("limit, status", [
    (1, 200),
    (100, 200),
    (0, 422),
    (101, 422),
])
def test_limit_boundaries(client, limit, status):
    response = client.get("/tasks", params={"limit": limit})
    assert response.status_code == status
```

**Expected behavior:** The endpoint accepts exactly the valid boundary values shown and rejects values outside the documented range. The test explains the contract and catches off-by-one regressions.

## Recap

- Coverage reports reveal unexecuted code, not correctness by themselves.
- Add tests for meaningful branches and boundary values.
- Prefer strong, clear assertions over chasing a percentage.
- Keep test state reproducible and generated reports out of source control unless needed.

## References

- [Coverage.py documentation](https://coverage.readthedocs.io/en/latest/)

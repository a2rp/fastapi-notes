# Chapter 073 - Test Validation Errors and Response Contracts

An API contract includes accepted inputs, rejected inputs, status codes, and response fields. Tests should protect that contract so a future change does not accidentally accept invalid data or expose internal fields.

## Test invalid request data

Suppose a request model requires a non-empty name no longer than 50 characters:

```python
from pydantic import BaseModel, Field


class ProductCreate(BaseModel):
    name: str = Field(min_length=1, max_length=50)
```

Test missing and invalid values through the HTTP route:

```python
def test_blank_name_is_rejected():
    response = client.post("/products", json={"name": ""})
    assert response.status_code == 422


def test_missing_name_is_rejected():
    response = client.post("/products", json={})
    assert response.status_code == 422
```

Validation response details can include field locations and error categories. Assert the stable parts your client relies on; avoid tying every test to incidental wording if that wording is not part of your promised contract.

## Check the response model hides internal fields

A database row may contain internal attributes such as a password hash or moderation note. The route's response model should expose only public fields.

```python
class UserPublic(BaseModel):
    id: int
    display_name: str


@app.get("/users/{user_id}", response_model=UserPublic)
def read_user(user_id: int):
    return {
        "id": user_id,
        "display_name": "Ravi",
        "password_hash": "never-return-this",
    }
```

Test exact public keys:

```python
def test_user_response_contains_only_public_fields():
    response = client.get("/users/7")
    assert response.status_code == 200
    assert response.json() == {"id": 7, "display_name": "Ravi"}
```

An exact object assertion catches extra fields. Use it when the response shape is intentionally fixed. If additional fields are allowed, assert the required fields and explicitly ensure sensitive values are absent.

## Test status and error contracts

```python
def test_unknown_product_has_not_found_contract():
    response = client.get("/products/99999")
    assert response.status_code == 404
    assert response.json() == {"detail": "Product not found"}
```

Keep client-visible error messages concise. Internal exception details belong in logs protected from untrusted readers.

## Exercises with answers

1. **What status does FastAPI commonly return for request validation failure?**  
   **Answer:** 422 Unprocessable Entity.

2. **Why test response keys, not only status code?**  
   **Answer:** A 200 response can still have missing, incorrect, or sensitive fields.

3. **Should tests depend on every character of a detailed validation message?**  
   **Answer:** Only if the exact text is part of the public contract. Otherwise test stable structure and the behavior that matters.

4. **Where should stack traces and raw SQL errors go?**  
   **Answer:** Protected server-side logs, not client responses.

## Coding challenge: ensure private data is absent

An endpoint returns a public account object. Write a test that checks the response contains an ID and email, but never includes a password hash.

**Solution:**

```python
def test_account_does_not_expose_password_hash():
    response = client.get("/accounts/12")
    assert response.status_code == 200
    data = response.json()
    assert data["id"] == 12
    assert "email" in data
    assert "password_hash" not in data
```

**Expected behavior:** The route returns the public account fields and omits internal credential data. A response model is an important protection, and the test guards against accidentally changing it.

## Recap

- Test valid and invalid request cases through the app boundary.
- Verify response shape and ensure internal fields stay private.
- Assert stable public behavior without overfitting to incidental error wording.
- Never return raw exception details to clients.

## References

- [FastAPI response models](https://fastapi.tiangolo.com/tutorial/response-model/)

# Chapter 084 - Apply API Security and Input Safety

An API is a boundary between clients and your application. Validate incoming data, authenticate users, authorize each action, limit resource use, and protect secrets. One control cannot replace the others: a valid schema does not prove that a caller is allowed to use the data.

## Validate input with request models

```python
from pydantic import BaseModel, Field


class CommentCreate(BaseModel):
    body: str = Field(min_length=1, max_length=2000)
    rating: int = Field(ge=1, le=5)
```

Validation rejects malformed or out-of-range values early. Also apply business-level checks, such as whether a referenced record exists and whether the authenticated user may modify it.

## Authenticate and authorize separately

Authentication answers “who is calling?” Authorization answers “may this caller perform this action on this resource?” Check ownership and permissions on every protected operation, including reads. A guessed resource ID must not let one user access another user's record.

```python
def require_owner(resource, current_user):
    if resource.owner_id != current_user.id:
        raise HTTPException(status_code=404, detail="Resource not found")
```

Whether to return 403 or conceal existence with 404 is an API policy choice; apply it consistently.

## Protect transport and secrets

Use HTTPS for credentials and private data in transit. Store secrets outside source code, rotate exposed credentials, and grant services only the permissions they need. Never log passwords, bearer tokens, or full secret-bearing request bodies.

## Limit abuse and unsafe payloads

Use request body size limits, timeouts, pagination caps, and rate limits appropriate to the endpoint. Avoid accepting arbitrary file paths, SQL fragments, shell commands, or URLs without strict validation and an explicit allowlist. Restrict upload types and sizes and store uploaded content safely.

CORS controls which browser origins may read cross-origin responses. It is not authentication and does not stop non-browser clients from calling an endpoint.

## Exercises with answers

1. **What is the difference between authentication and authorization?**  
   **Answer:** Authentication identifies the caller; authorization decides whether that caller may perform a specific action.

2. **Does a Pydantic-valid request prove permission?**  
   **Answer:** No. Validation checks the shape and values; authorization checks access rights.

3. **Does CORS protect an API from all unauthorized requests?**  
   **Answer:** No. CORS is a browser policy, not an authentication system.

4. **Name two controls that help limit resource abuse.**  
   **Answer:** Request-size limits and rate limits; timeouts and bounded pagination also help.

## Coding challenge: require resource ownership

Write a helper that raises 404 when a record is missing or does not belong to the current user, and otherwise returns it.

**Solution:**

```python
from fastapi import HTTPException


def get_owned_document(session, document_id: int, user):
    document = session.get(Document, document_id)
    if document is None or document.owner_id != user.id:
        raise HTTPException(status_code=404, detail="Document not found")
    return document
```

**Expected behavior:** The owner can continue using the returned document. A missing document and a document owned by someone else receive the same response, avoiding disclosure of another user's record existence if that matches the API's policy.

## Recap

- Validate inputs, authenticate callers, and authorize each resource action.
- Protect traffic with HTTPS and keep secrets out of code and logs.
- Limit payload sizes, request duration, pagination, and request rates.
- CORS is a browser control, not API authentication.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

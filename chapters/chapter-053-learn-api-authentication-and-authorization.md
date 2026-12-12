# Chapter 053: Learn API Authentication and Authorization

## Two different questions

Authentication asks, “Who is making this request?” Authorization asks, “Is this identity allowed to perform this action on this resource?” A valid identity does not automatically have access to every user or administrative operation.

A typical request flow is:

1. The client sends a credential, such as a bearer token or secure session cookie.
2. The API verifies the credential and derives a trusted identity.
3. The API checks that identity's permissions for the requested operation and resource.
4. The API performs the action or returns a denial.

Never trust a user ID, role, or permission supplied only in an unverified request body. Derive identity from verified credentials, then check access to the specific resource.

## Use dependencies to express checks

```python
from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()

def get_current_user():
    # Replace this placeholder with verified authentication.
    return {"id": 7, "role": "reader"}

@app.get("/profile")
def read_profile(user: dict = Depends(get_current_user)):
    return {"id": user["id"], "role": user["role"]}

@app.delete("/admin/users/{user_id}")
def delete_user(user_id: int, user: dict = Depends(get_current_user)):
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Insufficient permission")
    return {"deleted_user_id": user_id}
```

The placeholder `get_current_user` is not authentication; it always returns the same identity. It only shows how a trusted user value can flow into authorization logic. Never deploy a fixed identity or role like this.

## Apply least privilege

Give each user and service only the permissions needed for its task. Check authorization on every sensitive operation, including reads of private records. Avoid relying only on hidden buttons in a frontend: clients can call API paths directly. Separate `401 Unauthorized` (credentials are missing or invalid) from `403 Forbidden` (identity is known but lacks permission) according to the API's behavior.

## Exercises with solutions

### Exercise 1: Define authentication

What does authentication establish?

**Solution:** It verifies an identity or credential for the requester.

### Exercise 2: Define authorization

What does authorization decide?

**Solution:** Whether the authenticated identity may perform a particular action on a resource.

### Exercise 3: Choose a status

A valid user tries to delete an administrator-only record. Which status is commonly appropriate?

**Solution:** `403 Forbidden`, because the identity is valid but lacks permission.

## Coding challenge: Restrict a sensitive route

Write a dependency-driven route that returns a protected report only to an administrator. The authorization logic is:

```python
from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()

def get_verified_user():
    # Placeholder: replace with a real credential verification flow.
    return {"id": 7, "role": "reader"}

@app.get("/reports/private")
def private_report(user: dict = Depends(get_verified_user)):
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Insufficient permission")
    return {"report": "confidential data"}
```

**Expected behavior:** the sample reader receives 403. In a real system, authenticate the user securely, enforce per-resource access, and never use the placeholder identity provider.

## Recap

Authentication verifies who is calling; authorization checks what that identity can do. Derive identity from verified credentials, enforce least privilege on the server, and never trust client-supplied roles. Next, protect stored passwords with hashing.

## References

- [Security introduction](https://fastapi.tiangolo.com/tutorial/security/)

# Chapter 058: Use Roles and OAuth2 Scopes

## Permissions should be explicit

Authentication identifies a caller; authorization decides what the caller may do. A role groups permissions, such as `editor` or `reader`. An OAuth2 scope is a named permission associated with a token, such as `profile:read` or `orders:write`. Scopes are often useful for API permissions because they can describe what a token is allowed to access.

Do not trust a role or scope merely because it appears in a request. Verify the token signature and claims first, ensure the token is intended for this API, and then check the scope required by the operation.

## Declare scopes in the security scheme

```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="token",
    scopes={
        "profile:read": "Read the current profile",
        "reports:read": "Read reports",
    },
)
```

These names and descriptions appear in the API's security documentation. The scheme does not issue tokens or determine which scopes a real token contains; your identity provider and token verifier must do that.

## Check a required scope

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException, Security, status
from fastapi.security import OAuth2PasswordBearer, SecurityScopes

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="token",
    scopes={"profile:read": "Read the current profile"},
)

def get_current_user(
    security_scopes: SecurityScopes,
    token: Annotated[str, Depends(oauth2_scheme)],
):
    # Replace this placeholder with verified token decoding.
    claims = {"sub": "reader-1", "scope": "profile:read"}
    granted = set(claims["scope"].split())
    required = set(security_scopes.scopes)
    if not required.issubset(granted):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Insufficient permission",
        )
    return {"id": claims["sub"], "scopes": granted}

@app.get("/profile")
def read_profile(user=Security(get_current_user, scopes=["profile:read"])):
    return {"user_id": user["id"]}
```

The placeholder claims make the example readable, but they are not authenticated. In a real dependency, decode and validate the bearer token before using its claims. `Security` declares the required scope and makes it part of the generated security contract.

## Roles and scopes are not interchangeable automatically

An application may map roles to scopes, but define that mapping in one place and test it. A role like `admin` should not silently grant every future permission unless that is the intended policy. Check access to the specific record as well as the general operation; a user with `profile:read` should usually read their own profile, not every user's private profile.

## Exercises with solutions

### Exercise 1: Interpret a scope

What does `reports:read` conventionally describe?

**Solution:** Permission to read reports, subject to the API's policy and resource-level checks.

### Exercise 2: Missing scope

If a token is valid but lacks the route's required scope, which status is commonly appropriate?

**Solution:** `403 Forbidden`.

### Exercise 3: Trust claims too early?

Should the route check scopes before validating the token signature?

**Solution:** No. Claims are untrusted until the token is cryptographically and semantically verified.

## Coding challenge: Require a report-read scope

Adapt the dependency to require `reports:read`:

```python
from fastapi import Security

@app.get("/reports")
def list_reports(user=Security(get_current_user, scopes=["reports:read"])):
    return {"requested_by": user["id"], "reports": []}
```

For a complete local permission check, set the test placeholder's granted scopes to `{"reports:read"}` and verify the route succeeds; remove it and verify the route returns 403. **Solution behavior:** the required set must be a subset of the verified granted scopes. Replace the placeholder with real token verification before deployment.

## Recap

Scopes name token permissions, while roles group application permissions. Declare scopes in the security scheme, require them with `Security`, and check them only after token verification. Combine scope checks with resource ownership checks. Next, compare API keys and HTTP Basic authentication.

## References

- [OAuth2 scopes](https://fastapi.tiangolo.com/advanced/security/oauth2-scopes/)

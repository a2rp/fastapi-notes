# Chapter 056: Understand Password Login and Choose a Safe OAuth2 Flow

## Password form flow in FastAPI

FastAPI includes `OAuth2PasswordRequestForm` to parse the username and password form fields used by OAuth2's password grant. You may see it in older APIs and learning examples. It is important to distinguish framework support from a recommendation to use that grant for a new application.

The OAuth 2.0 Security Best Current Practice says the Resource Owner Password Credentials grant must not be used. It exposes user credentials to the client and does not fit multi-step authentication such as multi-factor login. Do not build a new browser or mobile login by collecting a user's password in your client and forwarding it to your API.

For browser and native apps, use a trusted identity provider with Authorization Code flow and PKCE. The user signs in at the authorization server; the client receives a code through a redirect and exchanges it securely. Your FastAPI service then verifies access tokens intended for that service. Use a maintained identity solution rather than implementing the authorization server yourself.

## Recognize a legacy password form endpoint

A legacy or controlled first-party system may expose a form endpoint like this. It illustrates request parsing only and is not a production recommendation:

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2PasswordRequestForm

app = FastAPI()

@app.post("/legacy-token")
async def legacy_token_form(
    form: Annotated[OAuth2PasswordRequestForm, Depends()],
):
    # A real legacy service would verify a password hash,
    # apply rate limits, and issue a short-lived token.
    return {"username_received": bool(form.username)}
```

The form data is not JSON. `OAuth2PasswordRequestForm` parses fields such as `username`, `password`, and optional scopes. The example intentionally does not issue a token or authenticate a user; parsing credentials is not sufficient security. If you must maintain such a legacy flow, restrict it, hash stored passwords, rate-limit attempts, use HTTPS, and plan a migration to a redirect-based login.

## Document a redirect-based scheme

A FastAPI resource server can describe an authorization-code scheme in its API contract:

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2AuthorizationCodeBearer

app = FastAPI()
oauth2_scheme = OAuth2AuthorizationCodeBearer(
    authorizationUrl="/authorize",
    tokenUrl="/token",
    scopes={"profile:read": "Read the signed-in user's profile"},
)

@app.get("/profile")
async def profile(token: Annotated[str, Depends(oauth2_scheme)]):
    # Verify issuer, signature, audience, expiry, and permissions here.
    return {"token_received": bool(token)}
```

The authorization and token URLs represent the identity provider's endpoints in the OpenAPI security description. In a real deployment, configure the correct provider values. The helper extracts a bearer token; it does not validate the token. Do not return the raw token, and do not treat its presence as proof of identity.

## Exercises with solutions

### Exercise 1: Is password grant recommended for new apps?

Should a new browser application collect a user's password and send it to a FastAPI password-grant endpoint?

**Solution:** No. Use a redirect-based Authorization Code flow with PKCE through a trusted identity provider.

### Exercise 2: What does the form helper do?

Does `OAuth2PasswordRequestForm` verify that a username and password are correct?

**Solution:** No. It parses form fields. The application must authenticate them, and the password grant itself should not be used for new production flows.

### Exercise 3: What does the bearer helper do?

Does `OAuth2AuthorizationCodeBearer` validate a token's signature?

**Solution:** No. It extracts the token and describes the scheme. A verifier must check signature, issuer, audience, expiry, and relevant permissions.

## Coding challenge: Declare a PKCE-compatible API security scheme

Define an authorization-code security scheme and a route that requires an Authorization header token to be present:

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2AuthorizationCodeBearer

app = FastAPI()
bearer_scheme = OAuth2AuthorizationCodeBearer(
    authorizationUrl="/authorize",
    tokenUrl="/token",
)

@app.get("/account")
async def account(token: Annotated[str, Depends(bearer_scheme)]):
    # Replace this check with verification against the configured issuer.
    # Do not trust claims until the signature and token purpose are verified.
    return {"token_present": bool(token)}
```

**Expected result:** the OpenAPI document describes the authorization-code scheme, and a request without a bearer token is rejected. A request with any bearer string reaches this demonstration handler, so this is only a scheme exercise. Before production, validate the token with a trusted verifier and enforce user permissions.

## Recap

FastAPI can parse legacy password forms, but that does not make the OAuth2 password grant suitable for new systems. Prefer Authorization Code with PKCE and a trusted identity provider. Bearer extraction is not token validation. Next, understand JWT access-token structure and verification.

## References

- [OAuth2 password flow](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)

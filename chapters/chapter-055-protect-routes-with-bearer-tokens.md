# Chapter 055: Protect Routes with Bearer Tokens

## What a bearer token is

A bearer token is a credential: whoever possesses it can present it to the API. Clients usually send it in the HTTP Authorization header:

```http
Authorization: Bearer example-token-value
```

Because possession is enough to use it, protect tokens as carefully as passwords. Use HTTPS, short lifetimes, secure storage in the client, and revocation or rotation plans. Never put a bearer token in a URL or log it.

## Declare an OAuth2 bearer scheme

FastAPI's `OAuth2PasswordBearer` extracts a bearer token and adds the security scheme to generated documentation:

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/private")
async def private_data(token: Annotated[str, Depends(oauth2_scheme)]):
    return {"received_token": bool(token)}
```

`tokenUrl="token"` describes where a client obtains a token. It does not implement that endpoint and does not validate the token. The example only demonstrates extraction; a real route must verify the token's signature, expiration, issuer, audience, and claims according to its authentication design before trusting it.

A request without a bearer token is rejected by the security dependency. A supplied arbitrary string is not automatically valid just because it was extracted.

## Keep the token out of the response

Do not return the raw token as in debugging output. The example returns only a Boolean to avoid echoing a credential. After verification, return safe user information or perform the requested operation. Avoid putting token values in exception messages.

## Exercises with solutions

### Exercise 1: Find the header

Which header carries a bearer token?

**Solution:** `Authorization`, typically with the value prefix `Bearer `.

### Exercise 2: Extraction versus validation

Does `OAuth2PasswordBearer` verify a JWT signature?

**Solution:** No. It extracts the bearer value and declares the security scheme; your application must validate it.

### Exercise 3: Protect the credential

Should a client send a bearer token in a query string?

**Solution:** No. URLs are commonly recorded in history and logs. Use the Authorization header over HTTPS.

## Coding challenge: Require a token for a route

Create a protected endpoint that only confirms a token was supplied:

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
bearer = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/account")
async def account(token: Annotated[str, Depends(bearer)]):
    # A real app verifies token cryptography and claims here.
    return {"authenticated_token_present": bool(token)}
```

Request `/account` without credentials and with `Authorization: Bearer demo-value`. **Expected behavior:** the request without a bearer token is rejected; the second reaches the handler. This is not a complete auth system because `demo-value` has not been verified.

## Recap

Bearer tokens are credentials sent in the Authorization header. FastAPI can extract and document them, but extraction is not verification. Validate tokens before trusting them, avoid exposing them, and send them only over HTTPS. Next, connect an OAuth2 password login flow to token issuance.

## References

- [OAuth2 with Password and Bearer](https://fastapi.tiangolo.com/tutorial/security/simple-oauth2/)

# Chapter 059: Use API Keys and Basic Authentication

## API keys

An API key is a credential an application presents to identify itself or a client. FastAPI can read a key from a header and describe it in the generated security documentation:

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import APIKeyHeader

app = FastAPI()
api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

async def require_api_key(
    api_key: Annotated[str | None, Depends(api_key_header)],
):
    if api_key is None or api_key != "replace-with-configured-secret":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid API key",
        )
    return {"client": "demo"}

@app.get("/partner-data")
async def partner_data(client=Depends(require_api_key)):
    return {"client": client["client"], "items": []}
```

The fixed comparison string is a placeholder and is not suitable for production. Load keys securely, issue a unique key per client, grant limited permissions, store verifiable hashes where appropriate, support rotation and revocation, and rate-limit usage. A single shared key makes it difficult to identify which client leaked it.

## HTTP Basic authentication

Basic authentication sends a username and password encoded in a header on each request. Base64 encoding is not encryption, so Basic auth must only be used over HTTPS. Verify credentials safely and never store plain passwords. FastAPI's `HTTPBasic` helper parses the header; your application still validates the user:

```python
import secrets
from typing import Annotated
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBasic, HTTPBasicCredentials

basic = HTTPBasic()

async def authenticate_basic(
    credentials: Annotated[HTTPBasicCredentials, Depends(basic)],
):
    user_ok = secrets.compare_digest(credentials.username, "demo-user")
    password_ok = secrets.compare_digest(credentials.password, "demo-password")
    if not (user_ok and password_ok):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials",
            headers={"WWW-Authenticate": "Basic"},
        )
    return credentials.username
```

The sample values must not be used in a deployed service. Real passwords should be checked against a password hash, and authentication endpoints should be rate-limited. For user-facing applications, a modern identity flow with short-lived tokens or secure sessions is usually preferable.

## Keep credentials out of URLs and logs

Never put API keys or passwords in query parameters. URLs can appear in history, access logs, referrer data, and monitoring. Redact Authorization and key headers from logs. Use HTTPS so credentials are protected in transit.

## Exercises with solutions

### Exercise 1: Is Base64 encryption?

Does Basic authentication's Base64 encoding protect a password by itself?

**Solution:** No. It is encoding, not encryption. Use HTTPS and secure credential handling.

### Exercise 2: Share one API key?

Why is one key shared by every client difficult to manage?

**Solution:** You cannot identify or revoke one client independently, and one leak affects all clients.

### Exercise 3: Put key in URL?

Should an API key be sent as `?key=...`?

**Solution:** No. Use a header or another appropriate secure mechanism and redact it from logs.

## Coding challenge: Protect one partner route

Use a header security helper and dependency to protect a route:

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import APIKeyHeader

app = FastAPI()
key_header = APIKeyHeader(name="X-Partner-Key", auto_error=False)
EXPECTED_KEY = "local-practice-only"

async def verify_partner_key(key: Annotated[str | None, Depends(key_header)]):
    if key != EXPECTED_KEY:
        raise HTTPException(status_code=401, detail="Invalid partner key")
    return True

@app.get("/partner/status", dependencies=[Depends(verify_partner_key)])
async def partner_status():
    return {"ready": True}
```

**Expected behavior:** a request without `X-Partner-Key` is rejected; one with the local practice value succeeds. Replace the hard-coded key with a unique managed credential, constant-time comparison, rotation, and revocation before any real deployment.

## Recap

API keys identify clients but need per-client scope, rotation, and protection. Basic auth sends reusable credentials each time and must use HTTPS. Both require server-side verification; helpers only parse and document credentials. Next, combine authentication with expiration, revocation, and safe login behavior.

## References

- [Security reference](https://fastapi.tiangolo.com/reference/security/)

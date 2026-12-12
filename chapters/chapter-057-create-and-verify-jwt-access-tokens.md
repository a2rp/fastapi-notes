# Chapter 057: Create and Verify JWT Access Tokens

## What a JWT contains

A JSON Web Token (JWT) is a compact token format often used to carry claims. A signed JWT typically has a header, payload, and signature separated by dots. The payload is encoded, not encrypted: anyone who obtains the token can usually read its claims. Do not put passwords, private data, or secrets in the payload.

A claim is a statement such as a subject (`sub`), issuer (`iss`), audience (`aud`), or expiration time (`exp`). A signature helps a verifier detect changes, but only if the verifier checks the signature using a trusted key and a fixed allowed algorithm.

## Create a short-lived token

Install and use a maintained JWT library. Keep the signing key in secret configuration, never in source control:

```python
from datetime import UTC, datetime, timedelta
import jwt

SECRET_KEY = "read-this-from-secret-settings"
ALGORITHM = "HS256"


def create_access_token(subject: str) -> str:
    now = datetime.now(UTC)
    claims = {
        "sub": subject,
        "iss": "reading-api",
        "aud": "reading-api-clients",
        "iat": now,
        "exp": now + timedelta(minutes=15),
    }
    return jwt.encode(claims, SECRET_KEY, algorithm=ALGORITHM)
```

The placeholder key must be replaced by a strong randomly generated secret supplied securely at runtime. A short expiration limits the time a stolen token remains usable. Applications also need a refresh or reauthentication plan.

## Verify the token before trusting claims

```python
from jwt.exceptions import InvalidTokenError


def decode_access_token(token: str) -> dict:
    return jwt.decode(
        token,
        SECRET_KEY,
        algorithms=[ALGORITHM],
        issuer="reading-api",
        audience="reading-api-clients",
    )

try:
    claims = decode_access_token(token)
    subject = claims["sub"]
except (InvalidTokenError, KeyError):
    # Return a safe 401 response from the API dependency.
    subject = None
```

Pass a fixed allowlist of algorithms to the library. Validate issuer, audience, expiration, and required claims; do not simply decode without verification. Then load the user and check whether the account is active and authorized. Signing a token does not replace permission checks on each protected resource.

## Token storage and revocation

Treat access tokens like credentials. Send them only over HTTPS and avoid logging them. A signed JWT is often self-contained, so revoking one before its expiration may require a denylist, short expiry, key rotation, or another session strategy. Choose a design that meets the application's risk and operational needs.

## Exercises with solutions

### Exercise 1: Is the payload secret?

Can someone who steals a signed JWT usually read its payload?

**Solution:** Yes. Signing does not encrypt the payload. Do not store secrets in JWT claims.

### Exercise 2: Why validate audience?

What does the `aud` claim help the API check?

**Solution:** It indicates the intended recipient; the API should reject a token meant for a different service or audience.

### Exercise 3: Allow all algorithms?

Should a verifier accept whatever algorithm name appears in an untrusted token header?

**Solution:** No. Configure a fixed allowlist of expected algorithms and verify the signature.

## Coding challenge: Issue and verify a short-lived practice token

Use a secret supplied through an environment variable and include a subject and short expiry:

```python
import os
from datetime import UTC, datetime, timedelta
import jwt
from jwt.exceptions import InvalidTokenError

secret = os.environ["JWT_SECRET"]


def issue(subject: str) -> str:
    now = datetime.now(UTC)
    return jwt.encode(
        {"sub": subject, "exp": now + timedelta(minutes=10)},
        secret,
        algorithm="HS256",
    )


def verify(token: str) -> str | None:
    try:
        claims = jwt.decode(token, secret, algorithms=["HS256"])
        return claims.get("sub")
    except InvalidTokenError:
        return None


sample = issue("learner-1")
print(verify(sample))  # learner-1
print(verify("not-a-token"))  # None
```

**Expected result:** the issued token verifies to `learner-1`; malformed or expired tokens return `None`. Configure a strong random `JWT_SECRET`, add issuer and audience checks in a real application, and never print production tokens.

## Recap

JWTs carry signed claims but are not encrypted. Use short expiration, strong secret or key management, fixed algorithms, and validation for signature, issuer, audience, expiry, and subject. Treat tokens as secrets and still perform authorization checks. Next, add OAuth2 scopes to express permissions.

## References

- [OAuth2 JWT tokens](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)

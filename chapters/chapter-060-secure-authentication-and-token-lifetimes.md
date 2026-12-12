# Chapter 060: Secure Authentication and Token Lifetimes

## Short-lived access tokens

An access token should have only the permissions and lifetime needed for its purpose. A short expiration reduces the usefulness of a stolen token, but does not immediately revoke it. Validate its expiration on every protected request, and consider issuer, audience, key rotation, and permission claims as well.

```python
from datetime import UTC, datetime, timedelta

ACCESS_TOKEN_MINUTES = 15


def expiration_time():
    return datetime.now(UTC) + timedelta(minutes=ACCESS_TOKEN_MINUTES)
```

Use timezone-aware UTC timestamps. The JWT library should encode the expiration in the expected form and reject expired tokens during verification. Avoid tokens that last indefinitely.

## Refresh and revocation design

A refresh token can obtain a new access token without asking the user to sign in again. Because refresh tokens live longer, store and transmit them more carefully. Common protections include rotation after each use, detection of token reuse, revocation on logout or account compromise, and server-side storage of a hash or session identifier. Do not store long-lived refresh tokens in browser local storage without considering cross-site scripting risk.

A self-contained JWT may be valid until its expiry even after a user logs out. If immediate revocation matters, keep server-side session state or a denylist and check it. This adds operational state but gives the application a way to invalidate credentials.

## Protect the login process

Use rate limits and monitoring to reduce password guessing. Use generic error messages so responses do not reveal whether an account exists. Support multi-factor authentication where risk requires it. Provide secure account recovery, revoke sessions after password reset when appropriate, and alert users to important security events.

For browser cookies, use HTTPS and appropriate `Secure`, `HttpOnly`, and `SameSite` settings. Cookie-based authentication also needs protection against cross-site request forgery (CSRF). Bearer tokens and cookies have different browser threat models; choose deliberately rather than mixing patterns without understanding them.

## Exercises with solutions

### Exercise 1: Infinite access token

Why is an access token with no expiration risky?

**Solution:** A stolen token could remain useful indefinitely unless the service has another revocation mechanism.

### Exercise 2: Refresh token reuse

What can refresh-token rotation help detect?

**Solution:** Reuse of an older refresh token may indicate theft or replay and can trigger revocation of the token family or session.

### Exercise 3: Cookie protection

Name two important flags for a sensitive authentication cookie.

**Solution:** `Secure` and `HttpOnly`; choose `SameSite` as well and handle CSRF appropriately.

## Coding challenge: Create a bounded token expiration

Write a helper that returns an expiry timestamp for a short-lived access token and rejects unreasonable configured lifetimes:

```python
from datetime import UTC, datetime, timedelta

MAX_ACCESS_MINUTES = 60


def access_expiration(minutes: int = 15):
    if not 1 <= minutes <= MAX_ACCESS_MINUTES:
        raise ValueError("access-token lifetime must be from 1 to 60 minutes")
    return datetime.now(UTC) + timedelta(minutes=minutes)


expires_at = access_expiration(15)
print(expires_at.tzinfo is not None)  # True
```

**Expected result:** valid values produce a timezone-aware UTC expiry; zero or more than 60 minutes raises `ValueError`. The helper does not implement token signing, revocation, refresh, or authentication by itself.

## Recap

Use short-lived, narrowly scoped access tokens; design refresh rotation and revocation; and protect login, recovery, and browser storage. Generic errors, rate limits, multi-factor options, and secure cookies reduce common risks. Next, begin the data layer with relational database basics.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

# Chapter 052: Keep Secrets Out of Source Code

## What counts as a secret?

Secrets include database passwords, signing keys, API tokens, private certificates, and credentials for external services. If a secret is committed to a public repository, deleting the line later does not make the exposed value safe: the old value may remain in repository history or have been copied already.

Read secrets from the runtime environment or a managed secret store. Do not put them in Python files, sample requests, screenshots, logs, exception messages, or documentation. A `.gitignore` rule prevents new untracked files from being added accidentally, but it does not remove a secret that was already committed.

## Generate unpredictable values

Use a cryptographically secure random generator for new application secrets:

```python
import secrets

new_secret = secrets.token_urlsafe(32)
print(new_secret)
```

Generate this in a secure environment and store the result in the deployment's secret configuration. Do not generate a different signing key on each application startup if tokens must remain valid across restarts; configure one stable secret and rotate it deliberately.

## Rotate a compromised secret

If a credential may have leaked, revoke or rotate it at the system that issued it. Update every application that uses it, remove it from current files and history where appropriate, and inspect logs and access records. Treat the previous value as compromised even after removing it from a branch.

Use separate credentials for development, tests, staging, and production. Grant each credential only the permissions it needs. If an application does not need a secret at all, do not give it one.

## Exercises with solutions

### Exercise 1: Is `.gitignore` enough?

A secret was committed last week, then `.env` was added to `.gitignore`. Is the old secret safe now?

**Solution:** No. Revoke or rotate it; ignore rules do not erase previous commits or copies.

### Exercise 2: Generate a secure token

Which standard Python module can generate unpredictable URL-safe random text?

**Solution:** `secrets`, for example `secrets.token_urlsafe(32)`.

### Exercise 3: Log credentials?

Should an API log the full Authorization header to help debugging?

**Solution:** No. Redact credentials and log a safe request identifier instead.

## Coding challenge: Fail fast when a required key is absent

Read a required token from the environment without printing it:

```python
import os

api_token = os.environ.get("EXTERNAL_API_TOKEN")
if not api_token:
    raise RuntimeError("EXTERNAL_API_TOKEN must be configured")

# Use api_token in the external client configuration.
# Never print or return api_token.
```

**Expected behavior:** the app stops with a safe configuration message when the variable is absent; when provided, the token is available to configure the client but is not printed. Configure the value in your deployment's secret store.

## Recap

Keep secrets out of source, logs, examples, and responses. Generate strong random values, scope credentials narrowly, and rotate exposed values at their source. `.gitignore` prevents accidents but does not erase committed secrets. Next, learn authentication and authorization fundamentals.

## References

- [FastAPI settings](https://fastapi.tiangolo.com/advanced/settings/)

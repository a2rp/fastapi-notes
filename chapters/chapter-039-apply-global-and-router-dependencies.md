# Chapter 039: Apply Global and Router Dependencies

## Apply a dependency to a router

A router can apply a shared check to all its operations:

```python
from fastapi import APIRouter, Depends, Header, HTTPException

def require_training_header(x_training: str | None = Header(default=None)):
    if x_training != "enabled":
        raise HTTPException(status_code=403, detail="Training header required")

private_router = APIRouter(dependencies=[Depends(require_training_header)])

@private_router.get("/reports")
def reports():
    return []
```

The dependency runs before each route in the router. Its return value is discarded because the endpoint did not request it; the dependency exists to perform a check. If the endpoint needs a result such as the current user, declare it as a route parameter too.

## Apply a dependency to the whole app

```python
from fastapi import Depends, FastAPI

app = FastAPI(dependencies=[Depends(require_request_id)])
```

This makes the dependency apply to the operations in that FastAPI app. Use a global rule only when it is genuinely appropriate for every route. A login operation, health endpoint, or public callback may intentionally have different access requirements. Applying authentication globally without planning exceptions can make it impossible for a client to obtain credentials or check service health.

A mounted sub-application has its own app configuration; do not assume a parent app dependency automatically secures every mounted path. Review routers, mounts, and public endpoints together.

## Prefer explicit security boundaries

Router-level and global dependencies are convenient, but security rules should be easy to audit. Group protected routes clearly, use a dependency that performs actual verification, and test both allowed and denied requests. A header being present is not proof that it is valid. Never use the fixed example string above as a production secret.

## Exercises with solutions

### Exercise 1: Apply one check to every route in a router

Where can you place a shared dependency for all routes in an `APIRouter`?

**Solution:** Pass it in the router's `dependencies` list or the matching `include_router` configuration.

### Exercise 2: Does the endpoint receive the result?

If a dependency is attached only through `dependencies=[Depends(check)]`, is its return value passed to the route automatically?

**Solution:** No. It runs, but its return value is not assigned to a route parameter.

### Exercise 3: Spot an over-broad rule

Why can a global authentication dependency be problematic for a login route?

**Solution:** A login route may need to be callable before the client has authenticated; a global rule can block the process used to obtain credentials.

## Coding challenge: Protect a router and leave health public

Create a public health route and a protected reports router:

```python
from fastapi import APIRouter, Depends, FastAPI, Header, HTTPException

def require_key(x_report_key: str | None = Header(default=None)):
    if x_report_key != "demo-only":
        raise HTTPException(status_code=403, detail="Report access denied")

reports = APIRouter(dependencies=[Depends(require_key)])

@reports.get("/")
def list_reports():
    return ["daily"]

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}

app.include_router(reports, prefix="/reports")
```

**Expected behavior:** `/health` is public; `/reports/` rejects a request without the header and accepts `X-Report-Key: demo-only`. Replace the demonstration key with real managed authentication before deployment.

## Recap

Attach dependencies to a router or the whole app when they enforce shared behavior. A dependency added only for its side effect does not inject its result into the route. Keep public exceptions intentional and verify every protected path. Next, override dependencies in tests.

## References

- [Global dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/global-dependencies/)

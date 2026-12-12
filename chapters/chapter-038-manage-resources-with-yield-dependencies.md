# Chapter 038: Manage Resources with Yield Dependencies

## Resources need cleanup

A database session, open file, or temporary lock should not remain open after a request finishes. A dependency that uses `yield` can provide a resource before the yield and clean it up in a `finally` block afterward.

```python
from collections.abc import Generator
from fastapi import Depends, FastAPI

app = FastAPI()

class DemoSession:
    def close(self):
        print("session closed")

def get_session() -> Generator[DemoSession, None, None]:
    session = DemoSession()
    try:
        yield session
    finally:
        session.close()

@app.get("/records")
def list_records(session: DemoSession = Depends(get_session)):
    return {"records": [], "session_type": type(session).__name__}
```

FastAPI runs the dependency, takes the yielded object as the value injected into the route, and runs cleanup when the dependency's managed scope ends. The `finally` block also runs if route processing raises an exception, which is why cleanup belongs there.

## Use context managers where possible

A real database library may expose a context manager. The dependency can use it to guarantee closure:

```python
def get_session():
    with SessionLocal() as session:
        yield session
```

The exact pattern depends on the library's session API. Do not copy the `DemoSession` as a real database implementation; it only illustrates the lifecycle. For asynchronous resources, use the library's async context manager and `async with` when appropriate.

## Cleanup timing and streaming

Resource cleanup must fit how the response is produced. A normal JSON response is generated during route handling. A streaming response may continue sending data after the endpoint returns, so a resource used by the stream must remain available until the stream is finished. Understand the dependency scope options and lifecycle behavior of the installed framework version before tying a resource to a long-lived stream. Do not close a file or database session while a response generator still needs it.

Avoid storing a request-scoped session in a global variable. It can be reused concurrently across requests and leak data or connection state.

## Exercises with solutions

### Exercise 1: Where does the route get the session?

In the example, what value is injected into `session`?

**Solution:** The object yielded by `get_session()`.

### Exercise 2: Guarantee cleanup

Where should `session.close()` go so it runs after normal handling and errors?

**Solution:** In a `finally` block surrounding the `yield`, or in a context manager that guarantees cleanup.

### Exercise 3: Identify a streaming risk

Why can a dependency resource used by a stream need a longer lifetime than an ordinary response resource?

**Solution:** The stream may read from that resource after the route function returns; closing it too early breaks the stream.

## Coding challenge: Manage a temporary resource

Implement a small resource with an observable open/close lifecycle:

```python
from collections.abc import Generator
from fastapi import Depends, FastAPI

app = FastAPI()

class CounterResource:
    def __init__(self):
        self.value = 0

    def close(self):
        print("counter resource closed")

def get_counter() -> Generator[CounterResource, None, None]:
    resource = CounterResource()
    try:
        yield resource
    finally:
        resource.close()

@app.get("/counter")
def read_counter(counter: CounterResource = Depends(get_counter)):
    counter.value += 1
    return {"value": counter.value}
```

Call `/counter` twice. **Expected response:** each request returns `1` because each request receives a new resource. The server log shows cleanup after each request. This demonstrates request-scoped resources; it is not a persistent counter.

## Recap

Use `yield` dependencies to provide a resource and reliably release it. Put cleanup in `finally` or use a context manager. Be especially careful with streaming responses and never share request-scoped resources globally. Next, apply dependencies across routes or an entire application.

## References

- [Dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)

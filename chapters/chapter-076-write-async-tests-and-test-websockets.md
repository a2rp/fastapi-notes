# Chapter 076 - Write Async Tests and Test WebSockets

Most route tests can use the synchronous `TestClient`. Use async tests when the test itself must await async work, such as calling an async dependency directly or combining application requests with another async test tool.

## Test an ASGI app asynchronously

Install the async test dependencies:

```bash
python -m pip install pytest httpx anyio
```

Use `httpx.AsyncClient` with an ASGI transport:

```python
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app


@pytest.mark.anyio
async def test_async_health_endpoint():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        response = await client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

The test awaits both the client request and the response body result. ASGI transport invokes the app in-process. If your test relies on lifespan startup or shutdown, configure the test setup to run lifespan explicitly or use the context-managed `TestClient` approach for that case.

## Test a WebSocket endpoint

WebSocket tests are straightforward with `TestClient`'s WebSocket support:

```python
from fastapi import FastAPI, WebSocket
from fastapi.testclient import TestClient

app = FastAPI()


@app.websocket("/echo")
async def echo(websocket: WebSocket):
    await websocket.accept()
    message = await websocket.receive_text()
    await websocket.send_text(f"Echo: {message}")
    await websocket.close()


def test_echo_websocket():
    with TestClient(app) as client:
        with client.websocket_connect("/echo") as websocket:
            websocket.send_text("hello")
            assert websocket.receive_text() == "Echo: hello"
```

The context manager opens the connection and makes sure it closes after the test. Test normal messages, invalid input, disconnect handling, and any authorization rule your endpoint promises.

## Keep async test resources isolated

If multiple tests need an async database, use an async fixture and a dedicated test database. Avoid sharing one mutable session across concurrent tests. If the async plugin reports backend or fixture configuration issues, make the selected AnyIO backend explicit in a fixture where appropriate.

## Exercises with answers

1. **Why use an async HTTP client in an async test?**  
   **Answer:** The test can await HTTP calls and other asynchronous operations without blocking the event loop.

2. **What does `ASGITransport` provide?**  
   **Answer:** An in-process transport that sends HTTPX requests directly to the ASGI application.

3. **How can a WebSocket test guarantee connection cleanup?**  
   **Answer:** Use `websocket_connect()` as a context manager.

4. **Should async tests share one database session concurrently?**  
   **Answer:** No. Use isolated sessions and database state per concurrent task or test.

## Coding challenge: test a WebSocket greeting

An endpoint at `/greet` accepts a WebSocket, receives a name, and responds with `Hello, <name>!`. Write a test for the name `Asha`.

**Solution:**

```python
def test_greeting_websocket():
    with TestClient(app) as client:
        with client.websocket_connect("/greet") as websocket:
            websocket.send_text("Asha")
            assert websocket.receive_text() == "Hello, Asha!"
```

**Expected behavior:** The test opens the connection, sends the text, verifies the exact response, and then closes the socket cleanly when leaving the context.

## Recap

- Use async HTTP tests when the test needs async operations.
- ASGI transport can test HTTP endpoints without a server process.
- Test WebSockets with a managed connection context.
- Isolate async database sessions and run lifespan setup when required.

## References

- [FastAPI async tests](https://fastapi.tiangolo.com/advanced/async-tests/)

# Chapter 088 - Call External Services with HTTP Clients

FastAPI apps often call another API to retrieve a shipping quote, catalog entry, or account detail. Treat every external service as unreliable: it can be slow, unavailable, or return invalid data. Reuse clients, set timeouts, and translate failures into a stable response.

## Create a reusable async HTTP client

```python
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI, Request


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http_client = httpx.AsyncClient(
        timeout=httpx.Timeout(5.0),
        limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
    )
    try:
        yield
    finally:
        await app.state.http_client.aclose()


app = FastAPI(lifespan=lifespan)


def get_http_client(request: Request) -> httpx.AsyncClient:
    return request.app.state.http_client
```

A reusable client keeps connections available for reuse and is closed during application shutdown. Do not create a new client for every outbound request in a high-traffic route.

## Call an external API and handle failures

```python
from fastapi import Depends, HTTPException
import httpx


@app.get("/shipping/{postal_code}")
async def shipping_quote(
    postal_code: str,
    client: httpx.AsyncClient = Depends(get_http_client),
):
    try:
        response = await client.get(
            "https://shipping.example/api/quotes",
            params={"postal_code": postal_code},
        )
        response.raise_for_status()
        data = response.json()
    except httpx.TimeoutException:
        raise HTTPException(status_code=504, detail="Shipping service timed out")
    except httpx.HTTPStatusError:
        raise HTTPException(status_code=502, detail="Shipping service returned an error")
    except httpx.RequestError:
        raise HTTPException(status_code=502, detail="Shipping service is unavailable")

    return {"quote": data}
```

Validate the postal code before making the call. Validate or map the external response into your own output schema instead of blindly forwarding arbitrary data. Avoid accepting a complete target URL from a caller; that could create server-side request forgery risks.

## Add retries only when safe

Retries can help with temporary network failures, but they also multiply load. Use a small retry count, exponential backoff, jitter, and an overall deadline. Retry only operations that are safe to repeat, such as idempotent reads, or use an idempotency key for writes. Do not retry every 4xx response.

## Test external calls without the network

Use a mock transport or replace the client dependency in tests. This makes tests deterministic and avoids calling real services or using production credentials. Verify how your application behaves on timeout, non-success status, malformed data, and a successful response.

## Exercises with answers

1. **Why reuse an `AsyncClient`?**  
   **Answer:** It can reuse connections and avoids repeatedly creating client resources.

2. **Why set timeouts on external requests?**  
   **Answer:** To bound how long the API waits for an unreliable dependency.

3. **Should a route accept arbitrary URLs and fetch them?**  
   **Answer:** No. It can enable server-side request forgery and access to internal resources.

4. **When is retrying an external write safe?**  
   **Answer:** When the operation is idempotent or protected by a suitable idempotency mechanism, and retries are bounded.

## Coding challenge: map one external failure

Create a route that calls a dependency client and returns 504 when the request times out, while returning the decoded JSON on success.

**Solution:**

```python
@app.get("/exchange-rate")
async def exchange_rate(client: httpx.AsyncClient = Depends(get_http_client)):
    try:
        response = await client.get("https://rates.example/api/latest")
        response.raise_for_status()
    except httpx.TimeoutException:
        raise HTTPException(status_code=504, detail="Rate service timed out")
    except httpx.RequestError:
        raise HTTPException(status_code=502, detail="Rate service unavailable")
    return response.json()
```

**Expected behavior:** A successful call returns the service data. A timeout becomes a 504, and another connection failure becomes a 502. In a complete app, validate the returned data against a schema and use a mocked transport in tests.

## Recap

- Create shared HTTP clients during lifespan and close them at shutdown.
- Set timeouts, connection limits, and predictable error mappings.
- Validate external responses and never fetch arbitrary caller-supplied URLs.
- Retry only safe operations with bounded backoff.

## References

- [HTTPX async support](https://www.python-httpx.org/async/)

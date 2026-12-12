# Chapter 086 - Control Request Size, Timeouts, and Rate Limits

Every request consumes resources: network bandwidth, memory, database connections, and CPU. Limits help a service stay responsive when clients send large payloads, slow requests, or too many calls.

## Limit request body size

A Pydantic field limit restricts one value, but it does not automatically cap the total HTTP body size. Enforce an overall body limit at the reverse proxy or gateway, and consider an application-level ASGI limit when the deployment requires it. Do not rely only on the `Content-Length` header: a client may stream a body without providing a trustworthy size in advance.

For uploads, also validate file size while reading, accepted media type, and storage policy. Reject oversized requests with `413 Payload Too Large`. Avoid loading an unbounded upload fully into memory.

## Set timeouts on outbound calls

A slow remote service should not keep an API request waiting forever. Set connection and read timeouts in the client library and decide whether a timeout becomes a retry, a fallback, or a safe error response.

```python
import httpx

client = httpx.AsyncClient(
    timeout=httpx.Timeout(connect=2.0, read=5.0, write=5.0, pool=2.0)
)


async def get_catalog():
    response = await client.get("https://catalog.example/items")
    response.raise_for_status()
    return response.json()
```

In an application, create and close a reusable client during lifespan instead of creating a global client without cleanup. See the external-services chapter for a complete lifecycle pattern.

## Apply rate limits at the right layer

A rate limit controls how many requests a caller may make during a period. Different endpoints need different limits: login attempts, expensive searches, and ordinary reads have different costs. Identify callers using a trusted identity such as an authenticated account or an API key.

A limit stored only in a Python dictionary works only for a small demonstration: it resets on restart, is not shared across workers, and can grow without cleanup. Production rate limits usually use a shared store or an API gateway with an atomic counter and expiration. Consider proxy headers carefully; trust client IP headers only when a trusted proxy sets them.

Conceptual fixed-window algorithm:

```text
key = "rate:<trusted-client-id>:<time-window>"
count = atomic_increment(key)
if count == 1:
    set_expiration(key, window_duration)
if count > allowed_requests:
    return HTTP 429 with a retry hint
```

The increment and expiry operations should be coordinated atomically in the shared store. Return `429 Too Many Requests` and, where useful, a `Retry-After` header.

## Bound concurrency and queues

A connection pool or semaphore can limit simultaneous work against a dependency. A bounded queue can reject or defer excess background work. Limits should reflect the capacity of the database and downstream services; raising every limit may simply move overload elsewhere.

## Exercises with answers

1. **Why is checking only `Content-Length` insufficient for body limits?**  
   **Answer:** A client may omit or misstate it and stream data; the actual bytes read must also be bounded.

2. **Which response status commonly signals an oversized body?**  
   **Answer:** 413 Payload Too Large.

3. **Why does an in-memory rate counter fail across multiple workers?**  
   **Answer:** Each worker has separate memory, so callers can exceed the intended shared limit by spreading requests across workers.

4. **What status indicates a caller exceeded a rate limit?**  
   **Answer:** 429 Too Many Requests.

## Coding challenge: choose a rate-limit policy

An API allows 10 login attempts per account in a 15-minute period. Describe the shared key, the behavior at the limit, and what response to return.

**Solution:**

- Use a key such as `login:<normalized-account-id>:<15-minute-window>` in a shared store.
- Increment it atomically and set an expiration for the window.
- Permit attempts while the count is at most 10; reject later attempts until expiry.
- Return 429 and a `Retry-After` value when the policy can calculate it.
- Do not reveal whether an account exists; apply a consistent policy and log suspicious patterns safely.

**Expected behavior:** All application workers observe the same attempt count. Restarting one worker does not reset the account's limit.

## Recap

- Bound actual request bytes, especially for uploads.
- Set timeouts for network and database operations.
- Use shared, atomic rate-limit state when running multiple workers.
- Return clear 413 or 429 responses and size limits to dependency capacity.

## References

- [Starlette middleware](https://www.starlette.io/middleware/)

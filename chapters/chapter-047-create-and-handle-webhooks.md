# Chapter 047: Create and Handle Webhooks

## What a webhook is

A webhook is an HTTP request one system sends to another when an event happens. A payment provider might send an event when a payment succeeds; a repository service might send an event when code changes. Your FastAPI application exposes a route that receives the event. Unlike polling, the receiver does not repeatedly ask whether anything changed.

## Define a receiver endpoint

A basic receiver can validate the event body with a Pydantic model:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class EventInput(BaseModel):
    event_id: str
    event_type: str
    object_id: str

@app.post("/webhooks/events")
def receive_event(event: EventInput):
    return {"received": True, "event_id": event.event_id}
```

A successful response should be returned promptly. If processing takes a long time, validate and persist the event first, then enqueue durable work and respond. An in-process background task can be lost if the process exits.

## Verify the sender

Do not trust a webhook because the URL is difficult to guess. The receiver should verify the provider's signature according to that provider's exact signing scheme. A common pattern computes an HMAC over the raw request bytes and compares it safely:

```python
import hashlib
import hmac
from fastapi import FastAPI, Header, HTTPException, Request

app = FastAPI()
WEBHOOK_SECRET = b"load-this-from-secret-configuration"

@app.post("/webhooks/raw")
async def receive_signed_webhook(
    request: Request,
    x_signature: str | None = Header(default=None),
):
    body = await request.body()
    expected = hmac.new(WEBHOOK_SECRET, body, hashlib.sha256).hexdigest()
    if x_signature is None or not hmac.compare_digest(x_signature, expected):
        raise HTTPException(status_code=401, detail="Invalid webhook signature")
    return {"received": True}
```

This is an illustrative HMAC format, not a guarantee that every provider uses this header or exact algorithm. Follow the sender's documented signature rules, keep the secret out of source control, and compare signatures with a constant-time helper. If the provider includes a timestamp, verify its freshness to reduce replay risk.

## Make handling idempotent

Webhook senders often retry after timeouts or failures. The same event can arrive more than once. Store the provider's unique event ID and process an event only once, using an atomic database constraint or transaction. Returning success after duplicate detection tells the sender the event has been safely handled. Do not rely on an in-memory set when multiple workers or restarts are involved.

## Exercises with solutions

### Exercise 1: Identify the sender

In a webhook interaction, which system initiates the HTTP request?

**Solution:** The external system that observed the event sends the request to the receiving API.

### Exercise 2: Handle retries

Why should a webhook receiver track event IDs?

**Solution:** Senders may retry, and deduplication prevents a repeated event from applying the same change more than once.

### Exercise 3: Protect the receiver

Is an unguessable URL alone sufficient authentication for a webhook?

**Solution:** No. Verify the sender's signature or another authenticated mechanism and protect the signing secret.

## Coding challenge: Validate and acknowledge an event

Create a typed webhook receiver that acknowledges an event ID:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class InventoryEvent(BaseModel):
    event_id: str
    product_id: int
    change: int

@app.post("/webhooks/inventory")
def inventory_event(event: InventoryEvent):
    # A real app verifies the sender and stores event_id idempotently first.
    return {"accepted": True, "event_id": event.event_id}
```

Send `{"event_id":"evt-100","product_id":7,"change":-2}`. **Expected response:** it acknowledges `evt-100`. Before production use, add signature verification, a persistent idempotency record, and durable event processing.

## Recap

A webhook is an event-triggered HTTP request. Validate its body, authenticate the sender, respond promptly, and make processing idempotent because deliveries may repeat. Persist important work before acknowledging it. Next, document callback and event relationships in an API contract.

## References

- [OpenAPI webhooks](https://fastapi.tiangolo.com/advanced/openapi-webhooks/)

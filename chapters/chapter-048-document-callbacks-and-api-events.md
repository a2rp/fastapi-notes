# Chapter 048: Document Callbacks and API Events

## Callbacks and webhooks in an API contract

A callback is a request your application sends to a URL supplied or controlled by another API user after an operation or event. For example, an invoice API may call the user's endpoint when payment is complete. A webhook is commonly an event notification delivered to a receiver. Both involve HTTP messages, but the direction and the documented contract matter.

Documenting a callback does not automatically send the request. Your application still needs code that performs delivery, handles timeouts, secures the destination, retries safely, and reports failures. The callback operation definition describes what the receiving system should implement.

## Document an outgoing webhook event

FastAPI provides an `app.webhooks` router for describing webhook requests your application may send:

```python
from datetime import datetime
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class SubscriptionEvent(BaseModel):
    username: str
    monthly_fee: float
    start_date: datetime

@app.webhooks.post("new-subscription")
def new_subscription(event: SubscriptionEvent):
    """Describe the JSON body sent for a new subscription event."""
    pass
```

This registers the webhook contract in the generated OpenAPI schema; the function is not an ordinary incoming route that receives the event. When your application actually sends this event, it must implement the outbound HTTP request separately. The model documents the body shape.

## Document a callback operation

A callback can be attached to the operation that triggers it. A separate `APIRouter` can describe the external receiver's expected path and body, then pass its routes to the operation's `callbacks` argument. Callback path expressions can refer to values from the original request, such as a callback URL. This is advanced documentation behavior: those callback routes are descriptions for the external system and are not automatically served or called by the main app.

Before implementing a real callback, validate and restrict destination URLs to prevent server-side request forgery. Do not let a client make your server send requests to arbitrary internal addresses. Use allowlists or other destination controls, timeouts, HTTPS, signatures, retries with limits, and event IDs for deduplication.

## Exercises with solutions

### Exercise 1: Does documentation send a request?

Does adding `@app.webhooks.post(...)` by itself deliver a webhook to a customer?

**Solution:** No. It describes the outgoing event contract in the API schema. The application must separately implement delivery.

### Exercise 2: What does a callback router describe?

Does a callback operation attached to an endpoint necessarily become a live route on the main application?

**Solution:** No. It documents the external operation that the API user should implement.

### Exercise 3: Protect callback destinations

Why should an API validate a client-supplied callback URL before making an outbound request?

**Solution:** An unchecked URL could target private network resources or internal services. Restrict and validate destinations to prevent server-side request forgery.

## Coding challenge: Describe a report-ready webhook

Define the schema for an event your API may send when a report is ready:

```python
from datetime import datetime
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ReportReadyEvent(BaseModel):
    event_id: str
    report_id: int
    ready_at: datetime

@app.webhooks.post("report-ready")
def report_ready(event: ReportReadyEvent):
    """Describe the event delivered when report generation finishes."""
    pass
```

**Expected result:** the generated OpenAPI schema lists a `report-ready` webhook with a JSON body containing `event_id`, `report_id`, and `ready_at`. No network request is made by this declaration; implement delivery separately with secure destination checks and retry handling.

## Recap

Callbacks and webhooks describe event-driven HTTP contracts. FastAPI can include those contracts in OpenAPI, but documentation does not implement network delivery. Secure callback destinations and make delivery retryable and idempotent. Next, customize the generated OpenAPI documentation itself.

## References

- [OpenAPI callbacks](https://fastapi.tiangolo.com/advanced/openapi-callbacks/)

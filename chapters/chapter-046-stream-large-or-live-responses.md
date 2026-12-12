# Chapter 046: Stream Large or Live Responses

## Send data in chunks

A normal response is often built fully before it is sent. A `StreamingResponse` can send pieces as an iterator produces them. This is useful for large exports, generated text, or a live feed, because the application does not need to hold the entire body in memory at once.

```python
from collections.abc import Iterator
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

def csv_rows() -> Iterator[str]:
    yield "id,name\n"
    for row_id in range(1, 4):
        yield f"{row_id},item-{row_id}\n"

@app.get("/export.csv")
def export_csv():
    return StreamingResponse(csv_rows(), media_type="text/csv")
```

Each `yield` provides a chunk. The HTTP client receives the response as a stream. Do not assume that every `yield` corresponds exactly to a network packet; the server and network stack may buffer data.

An asynchronous generator can be used when each chunk comes from asynchronous I/O:

```python
async def async_lines():
    for number in range(3):
        yield f"update {number}\n"
```

Use `async def` because the generator participates in asynchronous work, not simply to label every endpoint async.

## Stream carefully

Once response headers or body bytes are sent, the server usually cannot switch to a different status code if a later chunk fails. Validate what can be validated before streaming. Handle generator exceptions, close files and database resources reliably, and respond to client disconnects. A resource used by the iterator must stay open for the stream's duration; a dependency that closes too early can break the stream.

Streaming does not eliminate bandwidth costs or guarantee a particular latency. Set an appropriate media type, consider cache behavior, and make clients able to handle partial delivery. Large data exports may be better generated as durable files or background jobs if they take a long time.

## Exercises with solutions

### Exercise 1: Choose a response style

Why might streaming a large CSV use less application memory than building one giant string?

**Solution:** The application produces and sends chunks incrementally instead of holding the entire CSV body in memory.

### Exercise 2: Change status late

Can an endpoint reliably change the HTTP status after it has already sent the first chunk?

**Solution:** Usually not; response headers have already been sent.

### Exercise 3: Resource lifetime

When should a file used by a streaming generator be closed?

**Solution:** After streaming finishes or is cancelled, using a lifecycle/context pattern that guarantees cleanup.

## Coding challenge: Stream numbered lines

Return five text lines incrementally:

```python
from collections.abc import Iterator
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

def make_lines() -> Iterator[str]:
    for number in range(1, 6):
        yield f"line {number}\n"

@app.get("/lines")
def lines():
    return StreamingResponse(make_lines(), media_type="text/plain")
```

Request `/lines`. **Expected body:** five lines from `line 1` through `line 5`. A client should read incrementally and tolerate a connection ending before all lines arrive.

## Recap

`StreamingResponse` sends iterator output incrementally, which can lower memory use for large responses. Plan for late errors, disconnects, resource cleanup, and client behavior. Next, receive webhook requests from external systems.

## References

- [StreamingResponse](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse)

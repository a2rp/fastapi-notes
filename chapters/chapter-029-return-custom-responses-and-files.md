# Chapter 029: Return Custom Responses and Files

## Let FastAPI handle ordinary JSON

For most APIs, return a Python dictionary or Pydantic model and let FastAPI serialize it. Use a response class when you need a different media type, direct response control, or file delivery. Match the response body with an appropriate `Content-Type`.

## Return plain text or HTML

```python
from fastapi import FastAPI
from fastapi.responses import HTMLResponse, PlainTextResponse

app = FastAPI()

@app.get("/plain", response_class=PlainTextResponse)
def plain_text():
    return "A short plain-text response"

@app.get("/welcome-page", response_class=HTMLResponse)
def welcome_page():
    return "<h1>Welcome</h1><p>This is a small HTML response.</p>"
```

Only return HTML that your application controls or has safely sanitized. Inserting untrusted text into HTML can create a cross-site scripting vulnerability.

## Offer a file for download

`FileResponse` sends a file from the server's filesystem:

```python
from fastapi.responses import FileResponse

@app.get("/download-guide")
def download_guide():
    return FileResponse(
        path="files/guide.txt",
        media_type="text/plain",
        filename="guide.txt",
    )
```

The path must be selected by the application, not assembled from an unchecked client value. Confirm that the file exists and that the caller is allowed to access it. A `filename` sets a suggested download name; it does not make the file safe to publish.

## Stream a response

`StreamingResponse` sends an iterator or async iterator in chunks instead of constructing the entire body first:

```python
from fastapi.responses import StreamingResponse

@app.get("/stream")
def stream_lines():
    def generate():
        for number in range(1, 4):
            yield f"line {number}\n"
    return StreamingResponse(generate(), media_type="text/plain")
```

Streaming can reduce memory use for large or generated content, but the client still needs to handle a stream. Handle errors and resource cleanup carefully; once response bytes have been sent, changing the status code is generally no longer possible.

## Return a custom JSON response

A direct `JSONResponse` can set status and headers explicitly:

```python
from fastapi.responses import JSONResponse

@app.get("/custom")
def custom_response():
    return JSONResponse(
        content={"message": "Created"},
        status_code=201,
        headers={"X-Result-Type": "example"},
    )
```

Direct response objects bypass some automatic response-model behavior, so use them only when needed and document the output contract. If you need normal validation and filtering, prefer `response_model`.

## Exercises with solutions

### Exercise 1: Send plain text

Which response class is suited to plain text?

**Solution:** `PlainTextResponse`.

### Exercise 2: Download a server file

Which response class is designed to send a file path?

**Solution:** `FileResponse`.

### Exercise 3: Avoid unsafe paths

Should a route use an arbitrary query-string filename as the `FileResponse` path?

**Solution:** No. Use a server-controlled path after checking authorization; never let unchecked input select arbitrary filesystem files.

## Coding challenge: Download a prepared report

Create an endpoint that returns a known report with a suggested download filename:

```python
from fastapi import FastAPI
from fastapi.responses import FileResponse

app = FastAPI()

@app.get("/reports/weekly")
def weekly_report():
    return FileResponse(
        path="reports/weekly-summary.csv",
        media_type="text/csv",
        filename="weekly-summary.csv",
    )
```

**Expected behavior:** if that server-side file exists and access is allowed, the client receives CSV content and a download filename. If the file is absent, handle that expected condition deliberately rather than exposing an uncontrolled filesystem error. This example assumes the report is a fixed application-selected file.

## Recap

Use built-in JSON serialization for ordinary API data. Choose `PlainTextResponse`, `HTMLResponse`, `FileResponse`, or `StreamingResponse` for special formats and delivery behavior. Keep file paths server-controlled and be aware that a direct response object may bypass response-model validation. Next, serve static files and HTML templates.

## References

- [Custom responses](https://fastapi.tiangolo.com/advanced/custom-response/)

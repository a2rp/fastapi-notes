# Chapter 042: Configure CORS for Browser Clients

## What CORS controls

Cross-Origin Resource Sharing (CORS) is a browser rule for requests made from one origin to another. An origin is the combination of scheme, host, and port. For example, a frontend at `http://localhost:5173` and an API at `http://localhost:8000` are different origins because their ports differ.

CORS is not authentication and does not stop command-line clients or other servers from sending requests. It controls whether a browser permits frontend JavaScript to read a cross-origin response under the server's CORS policy.

## Configure allowed origins

FastAPI uses Starlette's `CORSMiddleware`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

allowed_origins = [
    "http://localhost:5173",
    "https://app.example.test",
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=allowed_origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

Replace the example origins with the exact frontend origins for your application. `allow_methods` and `allow_headers` should include only what the frontend needs. A browser may send a preflight `OPTIONS` request before the actual request to ask whether the method and headers are allowed.

## Credentials and wildcards

Credentialed browser requests can include cookies or authorization information. When credentials are enabled, configure explicit allowed origins, methods, and headers instead of using broad wildcards. A wildcard origin does not mean “securely allow all my users”; it can make unintended origins able to read responses. CORS should complement a proper authentication and authorization system.

A browser client may need to send credentials explicitly, and cookies also need appropriate `SameSite`, `Secure`, and domain settings. The server's CORS configuration alone does not make cookies safe.

## Diagnose a CORS error

A CORS error in a browser often means the server response did not include headers that permit the page's origin or method. Check the browser's actual origin, including scheme and port; compare it with the allowed list; inspect preflight method and headers; and confirm middleware is installed on the app that handles that route. Do not “fix” every CORS issue by allowing every origin with credentials.

## Exercises with solutions

### Exercise 1: Compare origins

Are `http://localhost:5173` and `http://localhost:8000` the same origin?

**Solution:** No. Their ports differ.

### Exercise 2: Identify CORS's role

Does CORS replace API authentication?

**Solution:** No. CORS is a browser cross-origin policy; the API still needs authentication and authorization where required.

### Exercise 3: Credentials and wildcard

Should an application use a wildcard origin with credentialed requests as a general production configuration?

**Solution:** No. Specify the trusted origins, methods, and headers explicitly.

## Coding challenge: Allow one local frontend

Configure an API to accept browser requests from one local development origin:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=False,
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type"],
)

@app.get("/status")
def status():
    return {"ready": True}
```

Make a browser request from the listed origin and then from a different port. **Expected result:** the configured origin receives CORS permission for the declared methods and headers; the other origin does not. Non-browser tools are not blocked by CORS and still need normal API security.

## Recap

CORS controls browser access across origins. Configure the exact origin, methods, and headers needed, especially when credentials are involved. It is not an authentication mechanism. Next, manage application startup and shutdown with the lifespan protocol.

## References

- [CORS](https://fastapi.tiangolo.com/tutorial/cors/)

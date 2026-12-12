# Chapter 025: Read and Set Headers and Cookies

## Read request headers

HTTP headers carry metadata with a request. FastAPI's `Header` helper reads a named header and converts it according to the annotation:

```python
from typing import Annotated
from fastapi import FastAPI, Header

app = FastAPI()

@app.get("/client-info")
def client_info(user_agent: Annotated[str | None, Header()] = None):
    return {"user_agent": user_agent}
```

A request may include a `User-Agent` header. Python parameter names use underscores by convention; FastAPI maps underscores to hyphens for header names by default, so `user_agent` corresponds to `user-agent`. A header might be missing, so a default of `None` makes it optional.

Headers are not a safe place to assume identity unless the value is authenticated and verified. A client can send arbitrary custom headers.

## Read and set cookies

Cookies are small values a server asks a browser to store and send with future requests to the same site. Read one with `Cookie`:

```python
from typing import Annotated
from fastapi import Cookie

@app.get("/preferences")
def read_theme(theme: Annotated[str | None, Cookie()] = None):
    return {"theme": theme or "default"}
```

Set a cookie through the response object:

```python
from fastapi import Response

@app.post("/preferences/theme")
def save_theme(response: Response, theme: str):
    response.set_cookie(
        key="theme",
        value=theme,
        httponly=True,
        secure=True,
        samesite="lax",
        max_age=60 * 60 * 24 * 30,
    )
    return {"saved": True}
```

`httponly=True` prevents browser JavaScript from reading the cookie. `secure=True` instructs browsers to send it only over HTTPS. `samesite` helps control cross-site sending. Choose cookie settings according to how the application works; a local plain-HTTP development setup may need a development-only adjustment for `secure`, but production authentication cookies should use HTTPS and carefully selected flags.

Cookies are not automatically encrypted or trusted. Do not store passwords or sensitive personal data directly in them. Authentication cookies need a deliberate design for signing, expiration, rotation, and cross-site request protections.

## Exercises with solutions

### Exercise 1: Read a header

Which helper reads a request header in a FastAPI parameter?

**Solution:** `Header`.

### Exercise 2: Set a browser cookie

Which response method sets a cookie?

**Solution:** `response.set_cookie(...)`.

### Exercise 3: Explain HttpOnly

What does `httponly=True` do?

**Solution:** It tells the browser not to expose that cookie to client-side JavaScript.

### Exercise 4: Protect a production cookie

Why is `secure=True` useful for a production authentication cookie?

**Solution:** It tells the browser to send that cookie only over HTTPS connections.

## Coding challenge: Remember a display preference

Read an optional `color_mode` cookie and set it to `dark`:

```python
from typing import Annotated
from fastapi import Cookie, FastAPI, Response

app = FastAPI()

@app.get("/settings")
def settings(color_mode: Annotated[str | None, Cookie()] = None):
    return {"color_mode": color_mode or "light"}

@app.post("/settings/dark")
def set_dark_mode(response: Response):
    response.set_cookie(
        key="color_mode",
        value="dark",
        httponly=True,
        secure=True,
        samesite="lax",
        max_age=3600,
    )
    return {"saved": True}
```

**Expected behavior:** a client with no cookie receives `light` from GET `/settings`. After POST `/settings/dark`, a browser stores the cookie and later sends it back. In plain HTTP local testing, a secure cookie may not be sent; use HTTPS for a production test.

## Recap

Use `Header` and `Cookie` to declare request metadata, and use `Response.set_cookie()` to set browser cookies. Treat all client-supplied metadata as untrusted, and configure sensitive cookies with HTTPS and suitable security flags. Next, handle errors with deliberate HTTP responses.

## References

- [Headers and cookies](https://fastapi.tiangolo.com/tutorial/header-params/)

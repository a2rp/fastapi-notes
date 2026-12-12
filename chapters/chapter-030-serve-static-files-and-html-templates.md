# Chapter 030: Serve Static Files and HTML Templates

## API responses and web pages

FastAPI is commonly used to build JSON APIs, but an application can also serve images, stylesheets, scripts, and HTML pages. Keep the distinction clear: static files are delivered as-is, while a template is rendered using server-provided values.

## Mount a static directory

Create a folder such as `static/` and place files inside it. Then mount that folder:

```python
from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles

app = FastAPI()
app.mount("/static", StaticFiles(directory="static"), name="static")
```

A file at `static/site.css` can then be requested at `/static/site.css`. The mount name helps identify this mounted application. Use an explicit static directory and do not place secrets, private uploads, or configuration files there. Anything mounted publicly should be treated as public content.

## Render an HTML template

Install the template engine package used by the application, create a `templates/` directory, and add a template such as `welcome.html`:

```html
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>{{ title }}</title></head>
  <body><h1>{{ heading }}</h1></body>
</html>
```

Configure a template renderer and pass the request plus context values:

```python
from fastapi import FastAPI, Request
from fastapi.templating import Jinja2Templates

app = FastAPI()
templates = Jinja2Templates(directory="templates")

@app.get("/page")
def page(request: Request):
    return templates.TemplateResponse(
        request=request,
        name="welcome.html",
        context={"title": "Welcome", "heading": "Hello, reader"},
    )
```

The template uses values from the context. Template engines normally escape variables in HTML templates, but keep auto-escaping enabled and do not mark untrusted content as safe. Templates are useful when the server returns a full page; a frontend application may instead request JSON from separate API routes.

## Static assets referenced by a page

An HTML page may reference `/static/site.css` or `/static/logo.svg`. Keep filenames stable and avoid exposing arbitrary filesystem paths. For public cacheable assets, configure caching thoughtfully; for private files, use an authenticated route rather than a public static mount.

## Exercises with solutions

### Exercise 1: Map a URL to a file

If `static/app.js` exists and the directory is mounted at `/static`, what URL path serves it?

**Solution:** `/static/app.js`.

### Exercise 2: Choose static or template

Should a generated page that inserts a user's display name be a static file or a template?

**Solution:** A template, because the server renders it using dynamic context data.

### Exercise 3: Protect private files

Should confidential reports be placed in a publicly mounted static directory?

**Solution:** No. Use an authenticated endpoint that checks access before returning the file.

## Coding challenge: Serve a page and a stylesheet

Mount `static/` and return a template that receives a heading:

```python
from fastapi import FastAPI, Request
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates

app = FastAPI()
app.mount("/static", StaticFiles(directory="static"), name="static")
templates = Jinja2Templates(directory="templates")

@app.get("/welcome")
def welcome(request: Request):
    return templates.TemplateResponse(
        request=request,
        name="welcome.html",
        context={"title": "Garden", "heading": "Welcome to the garden"},
    )
```

Create `templates/welcome.html` with `<h1>{{ heading }}</h1>` and create `static/site.css`. **Expected behavior:** `/welcome` returns rendered HTML with the heading, and `/static/site.css` serves the stylesheet. Install the template dependency before starting the app.

## Recap

Mount `StaticFiles` for public, fixed assets. Use templates when the server renders HTML with dynamic values, and keep template escaping enabled. Never publish private files through a public static mount. Next, organize routes into reusable routers.

## References

- [Static files](https://fastapi.tiangolo.com/tutorial/static-files/)

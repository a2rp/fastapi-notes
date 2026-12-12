# Chapter 005: Install FastAPI and Run Your First Server

## Learning goals

You will install the framework in the project environment, write an application, start a development server, and send your first request. Make sure the project environment from the previous chapter is active before installing anything.

## Install FastAPI

From the project directory, activate `.venv`, then install FastAPI with its standard command-line and server dependencies:

```powershell
python -m pip install "fastapi[standard]"
```

The square-bracket text selects optional dependencies commonly used for development. The quotes keep PowerShell from interpreting the brackets. Confirm that installation succeeded:

```powershell
python -m pip show fastapi
```

If you install the base package without the standard extras, you may need to install an ASGI server separately. For this learning path, the standard extras are convenient.

## Write the application

Create a file named `main.py` in the project folder:

```python
from fastapi import FastAPI

app = FastAPI(title="Reading List API")

@app.get("/")
def home():
    return {"message": "Your API is running"}

@app.get("/health")
def health_check():
    return {"status": "healthy"}
```

The file name `main.py` is a normal Python module. The variable `app` contains a FastAPI application object. The route decorator attaches each function to a method and path. The first route responds to `GET /`; the second responds to `GET /health`.

## Start the development server

With the environment active and the terminal in the same directory as `main.py`, run:

```powershell
fastapi dev main.py
```

The development server starts and prints a local address, commonly `http://127.0.0.1:8000`. Keep this terminal open while testing. Stop the process with `Ctrl+C`.

The development command watches project files and can reload the application after edits. It is intended for local development. Production deployment uses a different operating mode, which is covered later.

If the command-line entry point is unavailable but Uvicorn is installed, the equivalent module command is:

```powershell
python -m uvicorn main:app --reload
```

`main:app` means “import the `app` object from the `main` Python module.” `--reload` enables development reload behavior. Do not enable reload for a production server.

## Send requests and inspect results

While the server runs, request these local paths with a browser or an HTTP client:

```text
GET http://127.0.0.1:8000/
GET http://127.0.0.1:8000/health
```

The first response body is:

```json
{"message":"Your API is running"}
```

The second is:

```json
{"status":"healthy"}
```

FastAPI also creates interactive API documentation for your application. Open the local path `/docs` on the server to see the two operations and try them. The documentation is generated from the app; you did not write a separate page for these routes.

## Understand the startup message

The server log tells you whether startup worked and which address and port it uses. `127.0.0.1` is the loopback address for your own computer. Port `8000` is the default in this example. If another program already uses that port, choose another with an option such as `--port 8001` in the server command, then use that port when sending requests.

If you see `ModuleNotFoundError: No module named 'fastapi'`, the package may have been installed outside the active environment. Activate `.venv` and run the installation command again using `python -m pip`. If you see an import error for `main`, verify the current directory and file name. If the browser cannot connect, check that the server process is still running and that the address and port match its output.

## Exercises with solutions

### Exercise 1: Install in the active environment

What command installs FastAPI and its standard extras using the current Python interpreter?

**Solution:** `python -m pip install "fastapi[standard]"`.

### Exercise 2: Read the import target

In `python -m uvicorn main:app --reload`, what do `main` and `app` identify?

**Solution:** `main` is the Python module (usually `main.py`); `app` is the application object defined inside that module.

### Exercise 3: Choose the local URL

If the server listens on port `8000`, what local path should you request for the health endpoint?

**Solution:** `http://127.0.0.1:8000/health`.

### Exercise 4: Stop the development server

What keyboard shortcut stops a server running in the terminal?

**Solution:** Press `Ctrl+C` in the terminal that is running the server.

## Coding challenge: Add a greeting endpoint

Add a route `/hello` that returns a JSON object with a greeting. Here is a complete solution:

```python
from fastapi import FastAPI

app = FastAPI(title="Greeting API")

@app.get("/")
def home():
    return {"message": "API ready"}

@app.get("/hello")
def hello():
    return {"greeting": "Hello, learner!"}
```

Start the server and request `/hello`. **Expected response:** `{"greeting":"Hello, learner!"}`. Change the greeting text, save the file, and verify that the development server reloads and returns the new value.

## Recap

Install packages inside the active project environment, create a `FastAPI` object, attach routes with decorators, and run a development server. A route is testable only while the server is running. Next, organize code so a growing API stays readable.

## References

- [FastAPI installation](https://fastapi.tiangolo.com/#installation)

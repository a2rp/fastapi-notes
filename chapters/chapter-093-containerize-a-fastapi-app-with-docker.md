# Chapter 093 - Containerize a FastAPI App with Docker

A container packages an application with the environment needed to run it. Docker images make local, test, and hosted environments more consistent. The image is a template; a running container is an instance of that image.

## Create a small FastAPI app

```python
# main.py
from fastapi import FastAPI

app = FastAPI()


@app.get("/health")
def health():
    return {"status": "ok"}
```

```text
# requirements.txt
fastapi
uvicorn[standard]
```

For a real release, pin and regularly update dependency versions using your project's lock or requirements process.

## Write a Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

RUN useradd --create-home appuser
COPY --chown=appuser:appuser . .
USER appuser

EXPOSE 8000
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`WORKDIR` sets the app directory, dependency copying before source code helps Docker reuse the dependency layer, and `USER` runs the service without root privileges. The `EXPOSE` line documents the container port; it does not publish that port on the host.

For production images, choose a supported base image, pin dependencies and consider pinning the base image by digest. Rebuild regularly to receive security fixes. A multi-stage build can separate build tools from the final runtime image when the project needs a compilation stage.

## Exclude local files from the build context

Create `.dockerignore`:

```text
.venv/
__pycache__/
.pytest_cache/
.git/
.env
*.pyc
```

This keeps local environments, secrets, and unnecessary files out of the build context. Never bake private credentials into an image. Provide runtime configuration through the deployment platform's secret mechanism.

## Build and run

```bash
docker build -t fastapi-demo .
docker run --rm -p 8000:8000 fastapi-demo
```

The mapping `8000:8000` connects host port 8000 to container port 8000. Open `/health` on the local host to check the response. Use `docker ps` to view running containers and `docker logs <container>` to inspect output.

Stop a running foreground container with Ctrl+C. The `--rm` flag removes the stopped container, while the image remains available.

## Exercises with answers

1. **What is the difference between an image and a container?**  
   **Answer:** An image is the built template; a container is a running or stopped instance created from it.

2. **Does `EXPOSE 8000` publish the port to the host?**  
   **Answer:** No. `docker run -p 8000:8000` publishes/maps the port.

3. **Why run as a non-root user?**  
   **Answer:** It limits the permissions available if the application is compromised.

4. **Why add `.env` to `.dockerignore`?**  
   **Answer:** To avoid copying local secrets into the build context and image.

## Coding challenge: package and run the health route

Build the sample image, run it with host port 9000 mapped to container port 8000, and state the route URL.

**Solution:**

```bash
docker build -t fastapi-demo .
docker run --rm -p 9000:8000 fastapi-demo
```

Request `http://localhost:9000/health` from the host.

**Expected behavior:** The app responds with `{"status": "ok"}`. The container process listens on port 8000, while clients connect to host port 9000.

## Recap

- A Dockerfile builds an image; a container runs that image.
- Keep build context small and exclude secrets and local files.
- Run the application as a non-root user and provide configuration at runtime.
- Map ports explicitly and rebuild images to incorporate maintained base and dependency versions.

## References

- [FastAPI Docker deployment](https://fastapi.tiangolo.com/deployment/docker/)

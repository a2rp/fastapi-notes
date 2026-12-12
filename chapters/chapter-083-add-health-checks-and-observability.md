# Chapter 083 - Add Health Checks and Observability

**Observability** helps you understand an application's internal state from its outputs. The three common signals are logs, metrics, and traces. Health endpoints are small HTTP checks that let an orchestrator decide whether to keep a process running or send traffic to it.

## Separate liveness and readiness

- **Liveness:** Is this process alive enough to keep running? A liveness check should be simple and should not fail merely because a temporary dependency is down.
- **Readiness:** Is this instance prepared to receive traffic? Readiness can include required dependency checks.

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()


@app.get("/health/live")
def live():
    return {"status": "alive"}


@app.get("/health/ready")
def ready():
    if not required_service_is_available():
        raise HTTPException(status_code=503, detail="Service not ready")
    return {"status": "ready"}
```

Do not include database passwords, internal hostnames, or raw exception messages in health responses. A readiness check should be quick and should check only dependencies necessary to serve requests.

## Track useful metrics

Metrics are numeric measurements over time, such as request count, latency, error rate, queue depth, and database pool use. Use a metrics library and monitoring system suitable for your deployment. Avoid high-cardinality labels such as user ID or raw URL, which can create excessive series and leak data.

## Follow a request with traces

A distributed trace connects work across services. Each request can have a trace ID and spans for database calls or external requests. Instrumentation libraries can propagate trace context. Do not invent your own correlation format when your organization already has one.

## Make failures diagnosable

A practical incident view combines:

- a request ID or trace ID to find related logs;
- a metric showing how often the failure occurs and its latency;
- a trace showing which operation is slow;
- a health state that explains whether the instance is available.

Keep dashboards and endpoints behind appropriate access controls. Operational details can help attackers map infrastructure if exposed publicly.

## Exercises with answers

1. **What is the difference between liveness and readiness?**  
   **Answer:** Liveness asks whether the process should keep running; readiness asks whether it should receive traffic now.

2. **Should a liveness check fail whenever a remote service has a brief outage?**  
   **Answer:** Usually not. That can cause unnecessary restarts and amplify an outage.

3. **Name the three common observability signals.**  
   **Answer:** Logs, metrics, and traces.

4. **Why avoid using user IDs as metric labels?**  
   **Answer:** They create high-cardinality metrics and can expose personal identifiers.

## Coding challenge: implement dependency readiness

Create a readiness endpoint that calls `database_is_ready()` and returns 503 when it returns false.

**Solution:**

```python
from fastapi import HTTPException


@app.get("/health/ready")
def readiness():
    if not database_is_ready():
        raise HTTPException(status_code=503, detail="Not ready")
    return {"status": "ready"}
```

**Expected behavior:** When the required database check succeeds, the endpoint returns 200 and `{"status": "ready"}`. When it fails, the endpoint returns 503 with a generic message, without disclosing connection credentials or internal exception details.

## Recap

- Use liveness to assess process survival and readiness to gate traffic.
- Combine logs, metrics, and traces to understand failures.
- Keep health checks fast and their responses free of sensitive details.
- Avoid high-cardinality or private labels in metrics.

## References

- [FastAPI middleware](https://fastapi.tiangolo.com/tutorial/middleware/)

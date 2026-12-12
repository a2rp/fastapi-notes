# Chapter 099 - Debug Common FastAPI and Deployment Problems

Debugging is a process: reproduce the problem, gather evidence, isolate the layer, make one change, and verify the result. Read the full traceback in protected logs, but expose only a safe message to the API caller.

## Common symptoms and first checks

| Symptom | First checks |
|---|---|
| App fails to start | Confirm the import path, active virtual environment, missing packages, and syntax errors. |
| Route returns 404 | Check HTTP method, route prefix, mounted path, proxy prefix, and whether the router was included. |
| Request returns 422 | Inspect the validation response location; compare query, path, and JSON field names and types. |
| Browser reports a CORS error | Check the exact origin, allowed methods and headers, and credential settings. CORS errors are browser enforcement, not proof the server was unreachable. |
| Request returns 500 | Find the matching server traceback using a request ID; inspect database and dependency logs. |
| Async app becomes slow | Look for synchronous blocking I/O inside `async def` routes. |
| Database fails under load | Check pool limits multiplied by worker count, connection exhaustion, long transactions, and database capacity. |
| Container works locally but not in deployment | Check bind address, published port, environment variables, container logs, health checks, and proxy configuration. |

## Use a disciplined checklist

1. Reproduce the failure with one clear request and note the method, URL, headers, and safe request body.
2. Record the status code, response body, time, and request ID.
3. Check whether failure is in the client, proxy, ASGI server, route, dependency, database, or external service.
4. Inspect protected logs and traces for that request ID.
5. Change one likely cause and repeat the exact request.
6. Add a regression test for the fixed behavior.

Useful local commands include:

```bash
python -m pytest -v
python -m uvicorn app.main:app --reload --log-level debug
docker logs <container-name>
docker ps
```

Debug logs can contain sensitive operational details. Use them only in controlled environments and avoid exposing them publicly.

## Read tracebacks from the bottom up

The last exception line usually names the error type and message; the frames above show the call path. Start at the point your code called a failing library, then inspect relevant inputs and configuration. Do not assume the last application frame is necessarily the root cause; the underlying exception may be further down the chain.

## Exercises with answers

1. **A request returns 422. What should you inspect first?**  
   **Answer:** The validation error's location and the request's field names, types, and body/query placement.

2. **A route works locally but returns 404 through a proxy. What may differ?**  
   **Answer:** The proxy path prefix, route mounting, root path configuration, or forwarded routing rules.

3. **Should debug tracebacks be returned to public clients?**  
   **Answer:** No. Keep them in protected logs and return a safe error response.

4. **Why add a regression test after a fix?**  
   **Answer:** It records the expected behavior and helps prevent the same failure from returning later.

## Coding challenge: turn a vague error into a useful report

A user says “the API is broken.” Write the minimum diagnostic questions that help reproduce the issue without asking for credentials or secret data.

**Solution:**

Ask for:

- the HTTP method and route path;
- approximate time and timezone;
- status code and safe response body;
- request ID, if available;
- whether it happens every time or only sometimes;
- a sanitized example of relevant input, with tokens and personal data removed.

**Expected behavior:** The report gives an operator enough information to locate relevant logs and reproduce the request while keeping credentials and personal data out of the support conversation.

## Recap

- Reproduce with a precise request and correlate it with a request ID.
- Diagnose by layer instead of changing several things at once.
- Protect logs and keep internal tracebacks out of public responses.
- Add a regression test after fixing a confirmed issue.

## References

- [FastAPI debugging](https://fastapi.tiangolo.com/tutorial/debugging/)

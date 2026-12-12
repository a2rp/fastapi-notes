# Chapter 081 - Create Custom Exception Handlers

An application can raise an exception when a requested resource is missing or a business rule is violated. FastAPI already handles `HTTPException`, and custom exception handlers let you map your own application errors to consistent HTTP responses.

## Define an application error

```python
class InventoryUnavailable(Exception):
    def __init__(self, product_id: int):
        self.product_id = product_id
```

Raise it from a service or route when the business condition occurs:

```python
@app.post("/products/{product_id}/reserve")
def reserve_product(product_id: int):
    if not inventory_has_stock(product_id):
        raise InventoryUnavailable(product_id)
    return {"reserved": True}
```

## Register an exception handler

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()


@app.exception_handler(InventoryUnavailable)
async def inventory_unavailable_handler(
    request: Request,
    exc: InventoryUnavailable,
):
    return JSONResponse(
        status_code=409,
        content={
            "error": "inventory_unavailable",
            "product_id": exc.product_id,
        },
    )
```

The handler converts the internal exception into a stable response contract. The request parameter is available for logging or request-specific context, but avoid returning secrets from it. Pick a status that matches the meaning; a conflict might use 409, while a missing resource may use 404.

## Handle unexpected errors safely

Unexpected exceptions should be logged by the server and return a generic 500 response. Do not expose stack traces, database messages, or environment configuration to callers. Configure logging and monitoring separately so operators can diagnose the failure.

Avoid catching every exception in each route and returning a success-shaped result. That hides errors and makes clients believe the operation worked.

## Keep handlers focused

Handlers should format errors consistently and choose the HTTP response. They should not contain complex business workflows. A clear architecture raises a domain error from the service and lets the application handler translate it into the API contract.

## Exercises with answers

1. **What is the handler's role?**  
   **Answer:** Convert a known exception into a safe, consistent HTTP response.

2. **Should a 500 response include a Python stack trace?**  
   **Answer:** No. Keep diagnostic details in protected server logs.

3. **Where should complex business rules live?**  
   **Answer:** In the service or domain layer, not inside the exception handler.

4. **Why return a stable error code such as `inventory_unavailable`?**  
   **Answer:** Clients can handle a predictable machine-readable value without depending on prose.

## Coding challenge: map a not-found domain error

Define `CustomerMissing`, raise it when a customer lookup fails, and register a handler returning status 404 with `{"error": "customer_not_found"}`.

**Solution:**

```python
class CustomerMissing(Exception):
    pass


@app.exception_handler(CustomerMissing)
async def customer_missing_handler(request: Request, exc: CustomerMissing):
    return JSONResponse(
        status_code=404,
        content={"error": "customer_not_found"},
    )
```

A service can raise `CustomerMissing()` when lookup returns no record. A route that calls that service then receives the standard not-found response from the handler.

**Expected behavior:** Every uncaught `CustomerMissing` raised while handling a request produces HTTP 404 and the same JSON error code.

## Recap

- Use custom exceptions to represent meaningful application failures.
- Register focused handlers to map them into stable HTTP contracts.
- Keep internal details in server-side logs, not client responses.
- Keep business logic out of generic error formatting.

## References

- [Handling errors](https://fastapi.tiangolo.com/tutorial/handling-errors/)

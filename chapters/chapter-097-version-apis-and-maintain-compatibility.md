# Chapter 097 - Version APIs and Maintain Compatibility

An API contract includes routes, field names, types, status codes, and error behavior. A breaking change can force every client to update at once. Versioning provides a path for change, but the best first step is often an additive change that does not break existing clients.

## Prefer compatible additions

Usually compatible additions include adding a new optional response field or adding a new endpoint. Potentially breaking changes include removing a field, renaming a route, changing a value's meaning, or making an optional request field required.

Treat changes according to the clients you support. Even an optional response field can break a poorly written client that rejects unknown keys, so communicate and test with actual consumers.

## Use route prefixes for explicit versions

```python
from fastapi import APIRouter, FastAPI

app = FastAPI()
v1 = APIRouter(prefix="/v1", tags=["v1"])
v2 = APIRouter(prefix="/v2", tags=["v2"])


@v1.get("/products/{product_id}")
def read_product_v1(product_id: int):
    return {"id": product_id, "name": "Notebook"}


@v2.get("/products/{product_id}")
def read_product_v2(product_id: int):
    return {"product": {"id": product_id, "name": "Notebook"}}


app.include_router(v1)
app.include_router(v2)
```

A version prefix is easy to understand and route. Other strategies, such as media-type versioning, are possible but require consistent client and server negotiation.

## Deprecate deliberately

When a version is being retired, publish a timeline, migration instructions, and a supported replacement. Add deprecation or sunset metadata if your API policy uses it. Monitor usage by version without logging sensitive data. Keep old and new contracts isolated enough that changes to one do not accidentally alter the other.

## Keep internal models separate

Do not expose database models directly as the long-term API contract. Explicit request and response schemas make it easier to preserve a stable API while database tables evolve.

## Exercises with answers

1. **Give one example of a breaking API change.**  
   **Answer:** Removing a response field that existing clients rely on, or changing a required field's meaning.

2. **Why add optional fields carefully?**  
   **Answer:** Some clients may reject unknown fields despite the change being additive for tolerant clients.

3. **What is one benefit of `/v1` and `/v2` route prefixes?**  
   **Answer:** The version is explicit in the URL and routes can expose separate contracts.

4. **Why should response schemas be separate from database models?**  
   **Answer:** It prevents schema changes from unintentionally changing the public API and helps avoid exposing internal fields.

## Coding challenge: add a nonbreaking field

Your current product response contains `id` and `name`. Add an optional `description` response field without requiring clients to send it.

**Solution:**

```python
from pydantic import BaseModel


class ProductRead(BaseModel):
    id: int
    name: str
    description: str | None = None
```

The route can return `description=None` for existing records until data is added. Verify that important clients tolerate the field before rolling out the contract change.

**Expected behavior:** Existing clients that ignore unknown fields continue to use `id` and `name`; new clients may also read `description` when present.

## Recap

- Prefer additive changes and understand real client behavior.
- Use explicit versions for genuinely breaking contract changes.
- Communicate deprecation timelines and migration paths.
- Keep API schemas separate from database models.

## References

- [FastAPI bigger applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

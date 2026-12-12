# Chapter 023: Serialize Data and Control Output Fields

## Serialization turns values into a response format

Serialization converts an in-memory value into a format that can be sent to another program. FastAPI serializes common Python values and Pydantic models into JSON responses. For example, Python's `True` becomes JSON `true`, and `None` becomes JSON `null`.

```python
from pydantic import BaseModel

class Profile(BaseModel):
    name: str
    nickname: str | None = None

profile = Profile(name="Ravi")
print(profile.model_dump())
# {'name': 'Ravi', 'nickname': None}
```

`model_dump()` returns Python data. `model_dump(mode="json")` prepares values in JSON-compatible form, which is useful for types that need JSON encoding. Let FastAPI serialize ordinary endpoint responses rather than manually converting them to JSON text; returning a JSON string can cause the client to receive a string instead of the object it expected.

## Include or omit fields intentionally

Pydantic offers options to include or exclude fields during dumping:

```python
profile.model_dump(exclude_none=True)
profile.model_dump(include={"name"})
profile.model_dump(exclude={"nickname"})
```

These can be useful when shaping internal data or creating a partial update. For public API responses, a response model usually makes the contract clearer than a complicated set of include/exclude arguments.

A response model may omit fields that are unset or null using options such as `response_model_exclude_unset=True` or `response_model_exclude_none=True`. Only use these when clients should see a different output shape. In particular, missing and `null` are not always interchangeable: a client may treat an omitted field as unknown and `null` as explicitly empty.

## Handle field aliases

Python names sometimes need to differ from JSON field names, for example because a client contract uses a different naming convention. Pydantic supports field aliases, but alias behavior should be configured and tested deliberately. Avoid changing public JSON keys by accident: field names are part of the API contract, and clients may depend on them.

## Dates and non-JSON Python types

JSON has no native date, decimal, or UUID type. These values are represented using JSON-compatible forms, typically strings or numbers. Pydantic understands many standard types and serializes them appropriately. Decide the exact representation that clients should receive and test it. Do not convert an object to a string just to make serialization work if that produces an undocumented format.

## Exercises with solutions

### Exercise 1: Convert a model

What does `profile.model_dump()` return?

**Solution:** A Python dictionary containing the model fields and their values.

### Exercise 2: Exclude missing fields in a patch

Which option is useful to keep only fields actually provided by a client when preparing a partial update?

**Solution:** `model_dump(exclude_unset=True)`.

### Exercise 3: Distinguish null and omitted

Why might an API avoid always dropping `None` fields from a response?

**Solution:** A client may need to distinguish an explicitly empty/null value from a field that is absent or unknown.

## Coding challenge: Return a compact public profile

Build a response model with an optional nickname, but omit it from output when it is null:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ProfilePublic(BaseModel):
    name: str
    nickname: str | None = None

@app.get("/profile", response_model=ProfilePublic, response_model_exclude_none=True)
def read_profile():
    return {"name": "Ravi", "nickname": None, "internal_note": "not public"}
```

**Expected response:** `{"name":"Ravi"}`. The response model removes `internal_note`, and the configured option omits the null nickname. Remove `response_model_exclude_none=True` and observe that the response contract may include `"nickname": null` instead.

## Recap

Serialization converts Python values into JSON-compatible output. `model_dump()` creates Python data, and its JSON mode handles types that need JSON encoding. Include/exclude settings affect shape, so use them deliberately and test whether an absent field and a null field mean different things. Next, choose correct response status codes and headers.

## References

- [Pydantic serialization](https://docs.pydantic.dev/latest/concepts/serialization/)

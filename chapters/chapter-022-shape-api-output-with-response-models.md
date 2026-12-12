# Chapter 022: Shape API Output with Response Models

## Input and output are separate contracts

A request model defines what a client may send. A response model defines what the API promises to return. They may share some fields, but they often should be different: clients may submit a password during registration, while public responses must never return it.

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UserCreate(BaseModel):
    username: str
    password: str

class UserPublic(BaseModel):
    id: int
    username: str

@app.post("/users", response_model=UserPublic)
def create_user(user: UserCreate):
    saved = {
        "id": 1,
        "username": user.username,
        "password_hash": "stored-hash-placeholder",
    }
    return saved
```

FastAPI validates and filters the returned value through `UserPublic`. The response includes `id` and `username`, but excludes `password_hash`. The password submitted by the client is not returned either. A real app must hash passwords securely before storing them; the placeholder here only demonstrates output filtering.

## Response models document and validate

The `response_model` argument contributes to generated API documentation and validates returned data. If the route returns a missing or incorrectly typed required field, that is a server-side bug; FastAPI reports it as a response validation error rather than returning data that violates the advertised contract.

You can also use a model as the function return annotation in suitable cases, but `response_model=` is explicit and can be useful when the internal return type differs from the public model. If a route returns a list, declare a collection such as `list[UserPublic]`.

## Exclude selected output values carefully

Options such as `response_model_exclude_unset=True` can omit fields that were not set. These options can be useful, but a dedicated public response model is often easier to understand and safer than trying to remove sensitive fields from a large model with exclusions. Never rely on a response-filtering option as the only access control for private routes.

## Keep response values JSON-compatible

FastAPI serializes supported Python values into JSON. Models, dictionaries, lists, strings, numbers, booleans, and `None` are common response values. For custom types such as dates, use model serialization and documented encodings rather than manually building inconsistent JSON strings.

## Exercises with solutions

### Exercise 1: Hide a private field

A stored user has `id`, `username`, and `password_hash`. Which fields should a public profile model include?

**Solution:** Normally `id` and `username`, but not `password_hash`.

### Exercise 2: Declare a list response

How do you define a response model containing several `UserPublic` values?

**Solution:** Use `response_model=list[UserPublic]` on the route decorator.

### Exercise 3: Identify a bug location

If a route promised `UserPublic` but returned a string for the integer `id`, is this a client input error?

**Solution:** No. The handler created a response that violates its own contract, so it is a server-side programming error.

## Coding challenge: Return only public product data

Create an input model and a response model that hides an internal cost field:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ProductCreate(BaseModel):
    name: str
    price: float

class ProductPublic(BaseModel):
    id: int
    name: str
    price: float

@app.post("/products", response_model=ProductPublic)
def create_product(product: ProductCreate):
    return {
        "id": 1,
        "name": product.name,
        "price": product.price,
        "internal_cost": 2.1,
    }
```

Send `{"name":"Mug","price":8.0}`. **Expected response:** the output contains `id`, `name`, and `price`; `internal_cost` is omitted. This keeps server-only data outside the public API contract.

## Recap

Request models describe accepted input; response models describe safe, stable output. Use separate public models to prevent accidental data exposure and to validate the server's own response. Next, learn how returned models are serialized and how to control response fields.

## References

- [Response models](https://fastapi.tiangolo.com/tutorial/response-model/)

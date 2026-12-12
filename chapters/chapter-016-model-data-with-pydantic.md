# Chapter 016: Model Data with Pydantic

## A model describes expected data

A Pydantic model is a Python class that describes fields and their types. FastAPI uses it to parse and validate request data, document the API, and create a convenient object for your function.

```python
from pydantic import BaseModel

class ProductInput(BaseModel):
    name: str
    price: float
    in_stock: bool = True
```

The model says that `name` is text, `price` is numeric, and `in_stock` is a Boolean with a default. A request body such as `{"name":"Tea","price":3.5}` creates an object equivalent to:

```python
ProductInput(name="Tea", price=3.5, in_stock=True)
```

In a route, access values with attributes (`product.name`) rather than dictionary indexing:

```python
@app.post("/products")
def create_product(product: ProductInput):
    return {"name": product.name, "price": product.price}
```

## Pydantic validates model data

Required fields must be provided. Values must be compatible with the declared types and any configured constraints. If the body is missing `name` or has a price that cannot be parsed as a number, FastAPI returns a validation error rather than invoking the endpoint.

Validation is a boundary check, not a guarantee that the value makes business sense. A negative price is still a number. Add a constraint when the rule belongs to the data contract, and add a business check when a rule depends on current application state (for example, whether inventory is sufficient).

## Convert a model to regular Python data

Use `model_dump()` to create a dictionary from a Pydantic model:

```python
product = ProductInput(name="Tea", price=3.5)
record = product.model_dump()
print(record)
# {'name': 'Tea', 'price': 3.5, 'in_stock': True}
```

Use this when passing validated values to code that expects a dictionary or preparing a simple response. For a production database, the database model may be a different class; do not assume the request schema and storage entity must be identical.

## Keep input models intentional

A public input model should include fields clients are allowed to submit. Do not accept an internal field such as `is_admin` merely because the database record has it. Separate input and output models can make permissions and API behavior clearer. You can define a shared base model for common fields and derive specialized models, but avoid inheritance that hides the actual accepted contract.

Pydantic model field names are case-sensitive Python identifiers. Prefer clear names such as `published_at` and document how they map to JSON. JSON keys normally use the same spelling as the model fields unless aliases are configured.

## Example with an enum-like choice

A Python `Literal` type can restrict a field to a small set of accepted strings:

```python
from typing import Literal
from pydantic import BaseModel

class TicketInput(BaseModel):
    title: str
    priority: Literal["low", "normal", "high"] = "normal"
```

A body with `"priority":"urgent"` is rejected. Use a `Literal` for a tiny fixed choice, or an `Enum` when the choices are reused or need names.

## Exercises with solutions

### Exercise 1: Read a model

Which fields are required in `class UserInput(BaseModel): name: str; age: int; active: bool = True`?

**Solution:** `name` and `age` are required. `active` is optional because it has a default.

### Exercise 2: Access a model value

How do you read `price` from a variable named `product` that is a `ProductInput` instance?

**Solution:** `product.price`.

### Exercise 3: Convert to a dictionary

What method converts a Pydantic v2 model to a Python dictionary?

**Solution:** `model_dump()`.

### Exercise 4: Reject an unsupported choice

In the `TicketInput` model above, will `priority="urgent"` validate?

**Solution:** No. Only `low`, `normal`, or `high` are allowed.

## Coding challenge: Validate a profile

Define a model and endpoint for a profile with a username, age, and optional biography:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ProfileInput(BaseModel):
    username: str
    age: int
    biography: str | None = None

@app.post("/profiles")
def create_profile(profile: ProfileInput):
    return {
        "username": profile.username,
        "age": profile.age,
        "biography": profile.biography,
    }
```

Send `{"username":"Nila","age":22}`. **Expected result:** the returned biography is `null` because the model default is `None`. Send a string for `age`; validation rejects it if it cannot be interpreted as an integer.

## Recap

Pydantic models define structured data with types, required fields, and defaults. FastAPI uses those models to validate request bodies. Read model fields as attributes, use `model_dump()` when a dictionary is needed, and design input models to accept only data clients should control. Next, work with field defaults and constraints in more detail.

## References

- [Pydantic models](https://docs.pydantic.dev/latest/concepts/models/)

# Chapter 018: Build Nested Request Models

## Represent related objects clearly

Real request data often contains structured objects inside other objects. Pydantic models can refer to one another, so you can describe a JSON shape without manually indexing every dictionary.

```python
from pydantic import BaseModel

class AddressInput(BaseModel):
    city: str
    postal_code: str

class CustomerInput(BaseModel):
    name: str
    address: AddressInput
```

A valid body for `CustomerInput` is:

```json
{
  "name": "Asha",
  "address": {
    "city": "Pune",
    "postal_code": "411001"
  }
}
```

When FastAPI receives it, `customer.address` is an `AddressInput` object, so code can use `customer.address.city`. The nested model is validated too. If `postal_code` is missing, the request receives a validation error that points to the nested location.

## Lists of nested objects

A field can hold a list of another model:

```python
class ItemInput(BaseModel):
    name: str
    quantity: int

class OrderInput(BaseModel):
    customer_name: str
    items: list[ItemInput]
```

A body can contain:

```json
{
  "customer_name": "Asha",
  "items": [
    {"name": "Notebook", "quantity": 2},
    {"name": "Pen", "quantity": 5}
  ]
}
```

FastAPI and Pydantic validate each item in the list. If the second item's quantity is the word many and the model requires an integer, validation fails and the endpoint does not run.

## Reuse models without accepting unsafe fields

A nested structure may represent a user profile, address, order item, or settings object. Reusing a model avoids repeating the same shape, but reuse should not cause you to accept fields that clients must not control. For example, a public order input should not include a server-computed `total_price` unless clients are explicitly permitted to provide it. Calculate trusted values on the server.

For output, `model_dump()` converts nested models into nested dictionaries:

```python
order_data = order.model_dump()
```

The structure remains nested, ready for JSON serialization.

## Exercises with solutions

### Exercise 1: Access a nested value

Given `customer: CustomerInput`, how do you read the city?

**Solution:** `customer.address.city`.

### Exercise 2: Check a JSON shape

Does this body match `OrderInput` above?

```json
{"customer_name":"Asha","items":[{"name":"Pen","quantity":2}]}
```

**Solution:** Yes. It has the required customer name and a list containing an item with a string name and integer quantity.

### Exercise 3: Find invalid nested data

Why is `{"name":"Pen","quantity":"many"}` invalid for `ItemInput`?

**Solution:** `quantity` must be an integer, but the word many cannot be interpreted as one.

## Coding challenge: Create a delivery request

Define a model for a location and a delivery request containing a list of packages:

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class Location(BaseModel):
    city: str
    street: str

class Package(BaseModel):
    label: str
    weight_kg: float = Field(gt=0)

class DeliveryInput(BaseModel):
    recipient: str
    destination: Location
    packages: list[Package]

@app.post("/deliveries")
def create_delivery(delivery: DeliveryInput):
    return {
        "recipient": delivery.recipient,
        "city": delivery.destination.city,
        "package_count": len(delivery.packages),
    }
```

Send a body with one package whose weight is `1.5`. **Expected response:** recipient, destination city, and `package_count` of 1. A missing city or nonpositive weight fails validation.

## Recap

Nested Pydantic models represent nested JSON, and lists of models validate each element. Access nested values through attributes, and keep client-controlled input separate from values the server must calculate. Next, validate collection types such as lists and dictionaries.

## References

- [Nested models](https://fastapi.tiangolo.com/tutorial/body-nested-models/)

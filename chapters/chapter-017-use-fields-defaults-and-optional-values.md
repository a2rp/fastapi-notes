# Chapter 017: Use Fields, Defaults, and Optional Values

## Add rules to model fields

A type such as `str` or `int` describes a basic shape. Pydantic's `Field` adds constraints, defaults, and documentation to a model field:

```python
from typing import Annotated
from pydantic import BaseModel, Field

class ProductInput(BaseModel):
    name: Annotated[str, Field(min_length=2, max_length=80)]
    price: Annotated[float, Field(gt=0, description="Price must be positive")]
    quantity: Annotated[int, Field(ge=0)] = 0
```

Here, the name must have 2–80 characters, price must be greater than zero, and quantity may be zero or larger. Quantity defaults to zero, so a client can omit it. The generated schema can describe these rules to API clients.

## Required, optional, and nullable

These declarations have different meanings:

```python
class Example(BaseModel):
    required_text: str
    optional_text: str | None = None
    required_nullable_text: str | None
```

`required_text` must be present and contain text. `optional_text` may be omitted and will default to `None`. `required_nullable_text` must be present, but its value may be text or `None`. If you want a field to be both optional and nullable, provide a default such as `None`.

This distinction matters for update operations. A missing field can mean “leave the stored value as it is,” while an explicit null can mean “clear the value.” Pydantic can report which fields were supplied:

```python
provided = patch.model_dump(exclude_unset=True)
```

If a client sends only `{"done": true}`, `provided` contains only `done`; fields it omitted are not included. That makes it useful for PATCH operations.

## Use factories for mutable defaults

Do not write a mutable list as a direct default when each model should get its own list. Use `default_factory`:

```python
class BasketInput(BaseModel):
    items: list[str] = Field(default_factory=list)
```

Now two `BasketInput()` instances receive independent lists. A field default factory is called when a new model instance is created.

## Extra field behavior

Clients sometimes send an unexpected key. Decide whether your API ignores, allows, or rejects extra fields, and configure models consistently with that policy. For sensitive inputs, silently accepting an unrecognized spelling can hide client mistakes. Pydantic model configuration can forbid extras; later examples can apply one shared policy across request models. Whatever you choose, document it and test it.

## Exercises with solutions

### Exercise 1: Set a text limit

Require a `title` with at least 1 and at most 120 characters.

**Solution:** `title: Annotated[str, Field(min_length=1, max_length=120)]`.

### Exercise 2: Allow an optional description

Make `description` omittable and nullable.

**Solution:** `description: str | None = None`.

### Exercise 3: Require a nullable field

Declare a `nickname` that must be present but can be null.

**Solution:** `nickname: str | None` with no default.

### Exercise 4: Avoid a shared list default

How should a model define an independent empty `tags` list for each instance?

**Solution:** `tags: list[str] = Field(default_factory=list)`.

## Coding challenge: Validate a product input

Create a model with a trimmed-in-practice name constraint, positive price, optional description, and independent tags:

```python
from typing import Annotated
from pydantic import BaseModel, Field

class ProductInput(BaseModel):
    name: Annotated[str, Field(min_length=1, max_length=60)]
    price: Annotated[float, Field(gt=0)]
    description: str | None = None
    tags: list[str] = Field(default_factory=list)
```

Create two objects with `ProductInput(name="Tea", price=2.5)` and `ProductInput(name="Coffee", price=3)`. Append `"drink"` to the first object's tags. **Expected result:** the first model has `tags=["drink"]` and the second still has `tags=[]`. A zero or negative price fails validation.

## Recap

`Field` adds constraints and documentation, defaults determine whether a field can be omitted, and `None` determines whether a value can be null. Use `exclude_unset=True` to preserve omitted-versus-supplied meaning in partial updates, and `default_factory` for mutable defaults. Next, model nested data.

## References

- [Pydantic fields](https://docs.pydantic.dev/latest/concepts/fields/)

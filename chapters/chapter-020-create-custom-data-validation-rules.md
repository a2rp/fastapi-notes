# Chapter 020: Create Custom Data Validation Rules

## Use built-in rules first

Prefer built-in type annotations and constraints for common rules such as number ranges, string lengths, and required values. A custom validator is useful when a rule needs more logic, such as normalizing a code or comparing two fields.

## Validate one field

Pydantic v2 provides `field_validator` for a field-specific rule:

```python
from pydantic import BaseModel, field_validator

class AccountInput(BaseModel):
    username: str

    @field_validator("username")
    @classmethod
    def username_must_be_lowercase(cls, value: str) -> str:
        normalized = value.strip().lower()
        if not normalized:
            raise ValueError("username cannot be blank")
        if " " in normalized:
            raise ValueError("username cannot contain spaces")
        return normalized
```

The validator receives the parsed field value and must return the value that should be stored. Raising `ValueError` makes the request invalid and produces a structured validation response. This example trims surrounding whitespace, converts to lowercase, rejects an empty name, and disallows internal spaces.

Do not use a validator to silently change a value in a way the client would not expect. Normalization rules should be clear and consistent.

## Validate related fields together

A model-level validator can check a relationship between multiple fields. For example, an end date must not occur before a start date:

```python
from datetime import date
from pydantic import BaseModel, model_validator

class BookingInput(BaseModel):
    start: date
    end: date

    @model_validator(mode="after")
    def end_is_not_before_start(self):
        if self.end < self.start:
            raise ValueError("end must be on or after start")
        return self
```

The `after` validator receives a constructed model instance. It can inspect both fields and must return the instance when valid. Field-level checks should remain field-level; use a model validator for rules that genuinely compare fields.

## Keep errors useful and safe

Error messages should tell the client which input needs correction without revealing database details, file paths, secrets, or internal stack traces. A validator should be deterministic and quick. Avoid network calls or database queries inside ordinary data validators; those checks belong in application or service logic and may need dependency injection.

## Exercises with solutions

### Exercise 1: Choose a validator

A username must not be blank after trimming whitespace. Which validator fits?

**Solution:** A `field_validator` for `username`.

### Exercise 2: Cross-field rule

A reservation has `check_in` and `check_out`. Which validator should ensure checkout is not earlier than check-in?

**Solution:** A model-level validator, because it compares two fields.

### Exercise 3: Handle an invalid value

What should a custom Pydantic validator do when its rule fails?

**Solution:** Raise `ValueError` with a clear, safe message.

## Coding challenge: Normalize a tag and validate its length

Create a model that trims and lowercases a tag and then requires at least two characters:

```python
from pydantic import BaseModel, field_validator

class TagInput(BaseModel):
    value: str

    @field_validator("value")
    @classmethod
    def normalize_tag(cls, value: str) -> str:
        cleaned = value.strip().lower()
        if len(cleaned) < 2:
            raise ValueError("tag must contain at least two characters")
        if " " in cleaned:
            raise ValueError("tag cannot contain spaces")
        return cleaned
```

Construct `TagInput(value="  FastAPI  ")`. **Expected result:** the stored value is `fastapi`. Construct it with `value="x"`; validation fails with the clear message. The same normalization should be documented for clients so they understand how submitted values are handled.

## Recap

Use `field_validator` for one field and `model_validator` for rules involving multiple fields. Return normalized values deliberately, raise `ValueError` for invalid data, and keep validators fast and predictable. Next, handle unions and fixed sets of choices.

## References

- [Pydantic validators](https://docs.pydantic.dev/latest/concepts/validators/)

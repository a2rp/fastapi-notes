# Chapter 021: Handle Unions, Enums, and Discriminated Data

## Union types allow alternatives

A union says that a value may have one of several types. In modern Python, use `|`:

```python
from pydantic import BaseModel

class LookupInput(BaseModel):
    key: int | str
```

This model permits an integer or a string. In many JSON requests, numbers and strings are distinct, but loosely designed unions can still make intent unclear. Prefer a specific field type whenever possible.

## Use an enum for named choices

When a field accepts a small fixed set of values, an `Enum` gives those choices names:

```python
from enum import Enum
from pydantic import BaseModel

class OrderState(str, Enum):
    pending = "pending"
    shipped = "shipped"
    cancelled = "cancelled"

class OrderInput(BaseModel):
    state: OrderState
```

A client can send `{"state":"shipped"}`. An unsupported value such as `"lost"` fails validation. Since the enum also subclasses `str`, its members are convenient for JSON-oriented data. Use enum member names and serialized values intentionally; avoid changing public values casually because clients may depend on them.

For a tiny one-off choice, `Literal["small", "medium", "large"]` can be simpler. Reuse an enum when the values are meaningful across multiple models or operations.

## Discriminated unions identify the model variant

Suppose a notification can be an email or a text message. A discriminator field makes the choice explicit:

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field

class EmailNotice(BaseModel):
    kind: Literal["email"]
    address: str

class TextNotice(BaseModel):
    kind: Literal["text"]
    phone: str

Notice = Annotated[EmailNotice | TextNotice, Field(discriminator="kind")]

class NotificationInput(BaseModel):
    notice: Notice
```

The JSON body can use `{"notice":{"kind":"email","address":"reader@example.test"}}` or `{"notice":{"kind":"text","phone":"5550100"}}`. The `kind` value tells Pydantic which model shape to validate. The address and phone here are sample strings; a complete system may need stronger validation and verification.

## Exercises with solutions

### Exercise 1: Restrict a state

A job may be `queued`, `running`, or `complete`. Name a suitable type.

**Solution:** An enum such as `JobState(str, Enum)` with those three values, or a `Literal` union if it is used only once.

### Exercise 2: Select a variant

Why include `kind: Literal["email"]` in an email notification model?

**Solution:** It provides an explicit discriminator so validation can select the correct model among alternatives.

### Exercise 3: Reject a value

Will `state="lost"` validate for the `OrderState` enum above?

**Solution:** No. `lost` is not one of the declared enum values.

## Coding challenge: Model two payment choices

Validate either a cash payment or a card payment with a discriminator:

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field

class CashPayment(BaseModel):
    method: Literal["cash"]
    received_amount: float

class CardPayment(BaseModel):
    method: Literal["card"]
    last_four: str

Payment = Annotated[CashPayment | CardPayment, Field(discriminator="method")]

class CheckoutInput(BaseModel):
    payment: Payment
```

A valid cash body is `{"payment":{"method":"cash","received_amount":20}}`. A valid card body is `{"payment":{"method":"card","last_four":"1234"}}`. **Expected behavior:** the discriminator chooses the correct model; an unknown method or missing variant-specific field fails validation. In a real payment system, never accept or store raw card secrets in a casual model like this; use a compliant payment provider and follow its security requirements.

## Recap

Unions describe alternatives, enums name a controlled set of values, and discriminated unions use a field to select a nested model. Explicit choices make validation errors and API contracts easier to understand. Next, shape responses with response models.

## References

- [Pydantic unions](https://docs.pydantic.dev/latest/concepts/unions/)

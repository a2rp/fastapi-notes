# Chapter 019: Validate Lists, Dictionaries, and Sets

## Collections in request models

JSON can represent arrays and objects. In Python type hints, arrays are commonly represented as lists, and JSON objects are represented as dictionaries. Declare the element types so validation can inspect every value:

```python
from pydantic import BaseModel

class SurveyInput(BaseModel):
    answers: list[int]
    labels: dict[str, str]
```

A valid body might be:

```json
{"answers":[3,5,4],"labels":{"language":"Python","level":"beginner"}}
```

The `answers` list must contain integers. The `labels` dictionary must have string keys and string values. If one answer is text that cannot be interpreted as an integer, the model is invalid.

## Constrain a collection

Use `Field` to set a minimum or maximum item count:

```python
from typing import Annotated
from pydantic import BaseModel, Field

class BatchInput(BaseModel):
    codes: Annotated[list[str], Field(min_length=1, max_length=5)]
```

This model accepts between one and five codes. You can also constrain each item using a nested annotated type:

```python
Code = Annotated[str, Field(min_length=2, max_length=12)]

class BatchInput(BaseModel):
    codes: Annotated[list[Code], Field(min_length=1, max_length=5)]
```

Now the collection size and each string length have separate rules. Keep constraints tied to real product requirements; overly strict limits can reject useful data.

## Sets and unique values

A Python `set[str]` represents unique strings. JSON has no set type, so clients send an array. Pydantic can parse the array into a set, removing duplicates:

```python
from pydantic import BaseModel

class TopicInput(BaseModel):
    topics: set[str]
```

A set does not preserve a meaningful order. Use a list when order matters or duplicates should remain visible; use a set when uniqueness is part of the model. Be cautious when returning a set because JSON serialization must produce an array and its order should not be treated as stable.

## Nested collection validation

A model can combine lists, dictionaries, and nested models. For example, `list[AddressInput]` validates every address in a list, while `dict[str, int]` requires text keys and integer values. Read the type annotation from the outside in: `list[dict[str, int]]` means a list whose every element is a dictionary from strings to integers.

## Exercises with solutions

### Exercise 1: Read the type

What values are allowed by `scores: list[int]`?

**Solution:** A list whose elements are integers.

### Exercise 2: Limit a list

How would you require between 2 and 8 names in a model?

**Solution:** `names: Annotated[list[str], Field(min_length=2, max_length=8)]`.

### Exercise 3: Choose a collection

Should an ordered sequence of steps use a list or a set?

**Solution:** A list, because the order of steps matters and sets do not promise an order.

### Exercise 4: Read a nested type

What does `list[dict[str, int]]` describe?

**Solution:** A list of dictionaries where each key is a string and each value is an integer.

## Coding challenge: Validate a workshop signup

Accept a participant name and 1–4 unique session codes, each 2–8 characters long:

```python
from typing import Annotated
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()
SessionCode = Annotated[str, Field(min_length=2, max_length=8)]

class SignupInput(BaseModel):
    participant: str
    sessions: Annotated[set[SessionCode], Field(min_length=1, max_length=4)]

@app.post("/signups")
def create_signup(signup: SignupInput):
    return {
        "participant": signup.participant,
        "sessions": sorted(signup.sessions),
        "session_count": len(signup.sessions),
    }
```

Send `{"participant":"Ira","sessions":["api","python","api"]}`. **Expected response:** the duplicate `api` is represented once because the model uses a set, and `session_count` is 2. An empty list or a one-character code fails validation.

## Recap

Type list and dictionary contents explicitly, constrain both collection size and individual values when needed, and choose sets only when uniqueness matters more than order. JSON arrays can be validated as Python sets, but do not promise a set's ordering. Next, write custom validation rules for domain-specific values.

## References

- [Pydantic standard library types](https://docs.pydantic.dev/latest/concepts/types/)

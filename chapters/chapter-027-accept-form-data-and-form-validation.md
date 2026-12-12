# Chapter 027: Accept Form Data and Form Validation

## Forms are different from JSON bodies

A browser form commonly sends fields as `application/x-www-form-urlencoded` or `multipart/form-data`. A JSON request uses `application/json`. These body formats are different; one request body cannot simultaneously be parsed as an ordinary JSON model and as form data.

FastAPI's `Form` helper declares form fields:

```python
from typing import Annotated
from fastapi import FastAPI, Form

app = FastAPI()

@app.post("/contact")
def send_contact(
    name: Annotated[str, Form()],
    message: Annotated[str, Form()],
):
    return {"name": name, "message_length": len(message)}
```

A form submission supplies both required fields. If one is missing, FastAPI returns a validation response before the route runs. Basic type annotations and constraints can be used just as with other inputs.

## Optional form fields and constraints

```python
from typing import Annotated
from fastapi import Form

@app.post("/subscribe")
def subscribe(
    email: Annotated[str, Form(min_length=5, max_length=200)],
    weekly: Annotated[bool, Form()] = True,
):
    return {"email": email, "weekly": weekly}
```

This example checks a length, not whether an email address exists or belongs to the person. For identity or sensitive actions, verify the address through an appropriate workflow. Do not trust a form simply because it came from your own page; clients can send requests directly.

Install the form parsing dependency if your environment does not already include it. The standard FastAPI extras commonly provide the required multipart support.

## Forms and file uploads

A multipart form can contain both text fields and files. File uploads use `File` and `UploadFile`, which are covered separately. `UploadFile` is preferable for large uploads because it uses a file-like interface rather than loading all content into memory at once.

Form fields are often used by traditional browser submissions and by authentication flows that define form-encoded credentials. JSON is usually more convenient for application APIs, so choose the format that matches the client contract.

## Exercises with solutions

### Exercise 1: Choose the input helper

Which helper reads a form field rather than a JSON model field?

**Solution:** `Form`.

### Exercise 2: Identify the body format

A browser submits `application/x-www-form-urlencoded`. Should the route expect a JSON `BaseModel` body?

**Solution:** No. Declare the expected form fields with `Form`.

### Exercise 3: Treat client data safely

Does a posted email value prove that the user owns that mailbox?

**Solution:** No. It is only a value supplied by the client; ownership requires a verification process.

## Coding challenge: Accept a feedback form

Create a route that accepts a name and a feedback message:

```python
from typing import Annotated
from fastapi import FastAPI, Form

app = FastAPI()

@app.post("/feedback")
def feedback(
    name: Annotated[str, Form(min_length=1, max_length=80)],
    message: Annotated[str, Form(min_length=5, max_length=1000)],
):
    return {
        "received": True,
        "name": name,
        "message_length": len(message),
    }
```

Send a form with `name=Ira` and `message=Very helpful`. **Expected response:** `received` is true, the name is `Ira`, and the message length is 12. An empty name or a message shorter than five characters is rejected. This demonstration reports the message length instead of storing private feedback.

## Recap

Form data uses a different content type from JSON. Declare form fields with `Form`, validate them, and treat all submitted values as untrusted. Use multipart forms when text fields and files must travel together. Next, accept and validate uploaded files.

## References

- [Form data](https://fastapi.tiangolo.com/tutorial/request-forms/)

# Chapter 085 - Prevent Injection and Data Exposure

Injection happens when untrusted input changes the meaning of a command. Data exposure happens when an API reveals information a caller should not receive. Safe query APIs, explicit schemas, and resource-level authorization reduce these risks.

## Use parameterized database queries

SQLAlchemy expressions bind values as parameters:

```python
from sqlalchemy import select

statement = select(User).where(User.email == email_from_request)
user = session.scalar(statement)
```

Avoid constructing SQL by concatenating input:

```python
# Unsafe pattern: user input becomes part of SQL text.
sql = "SELECT * FROM users WHERE email = '" + email_from_request + "'"
```

If raw SQL is required, use bound parameters rather than string formatting:

```python
from sqlalchemy import text

statement = text("SELECT id, email FROM users WHERE email = :email")
row = session.execute(statement, {"email": email_from_request}).first()
```

## Do not let clients update arbitrary fields

Using a database model as an unrestricted input object can expose fields such as `is_admin`, account status, or internal notes. Define an explicit update schema containing only fields the caller is allowed to change.

```python
from pydantic import BaseModel, Field


class ProfileUpdate(BaseModel):
    display_name: str = Field(min_length=1, max_length=80)
```

Then update only those fields after checking the caller's authorization:

```python
profile.display_name = payload.display_name
session.commit()
```

This prevents mass assignment of fields that are not part of the public update contract.

## Return only intended fields

Use response models that expose safe fields. Avoid returning full ORM objects or `model_dump()` of internal records without reviewing their fields. An output schema should exclude password hashes, reset tokens, internal moderation data, and private configuration.

## Keep authorization attached to the query

Where practical, query for both the resource ID and its owner ID. That makes the access rule part of the data lookup:

```python
statement = select(Document).where(
    Document.id == document_id,
    Document.owner_id == current_user.id,
)
document = session.scalar(statement)
```

If no row matches, return the API's standard not-found response. Apply authorization to both reads and writes.

## Exercises with answers

1. **Why is SQL string concatenation dangerous?**  
   **Answer:** Untrusted input can change the SQL command's structure and intent.

2. **What protects against mass assignment?**  
   **Answer:** Explicit request schemas and deliberate assignment of allowed fields.

3. **Should a public response include a password hash?**  
   **Answer:** No. A password hash is sensitive authentication data and should remain server-side.

4. **Why include owner ID in a resource query?**  
   **Answer:** It ensures the result is scoped to the authorized owner rather than relying only on a client-supplied ID.

## Coding challenge: safely update a profile

Accept only a display name and update a profile only if it belongs to the current user.

**Solution:**

```python
class ProfileUpdate(BaseModel):
    display_name: str = Field(min_length=1, max_length=80)


def update_profile(session, profile_id: int, current_user, payload: ProfileUpdate):
    profile = session.scalar(
        select(Profile).where(
            Profile.id == profile_id,
            Profile.user_id == current_user.id,
        )
    )
    if profile is None:
        raise HTTPException(status_code=404, detail="Profile not found")

    profile.display_name = payload.display_name
    session.commit()
    session.refresh(profile)
    return profile
```

Use a response model that exposes only public profile values when returning `profile` from a route.

**Expected behavior:** The caller can change only the display name of their own profile. They cannot submit fields such as `user_id`, `is_admin`, or `password_hash` through this schema.

## Recap

- Use bound parameters or ORM expressions for database values.
- Define explicit update and response schemas.
- Scope resource queries by the authenticated owner where appropriate.
- Keep private and internal fields out of public responses.

## References

- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x00-header/)

# Chapter 066 - Use Transactions and Handle Database Errors

A **transaction** groups database changes into one unit. If every step succeeds, commit the transaction. If a step fails, roll it back so partial work is not left behind. Transactions are essential when one business action updates several rows.

## The basic transaction pattern

```python
from sqlalchemy.exc import SQLAlchemyError

try:
    session.add(order)
    session.add(order_line)
    session.commit()
except SQLAlchemyError:
    session.rollback()
    raise
```

Both inserts commit together. If either fails, the rollback cancels pending changes. In an API, catch known failures and translate them into useful HTTP responses. Do not return database exception text, SQL statements, credentials, or stack traces to a client.

## Handle a unique constraint conflict

Suppose usernames are unique. A route may receive an `IntegrityError` when a duplicate insert reaches the database. Checking first can improve the error message, but it cannot replace the database constraint: two simultaneous requests could both pass the check.

```python
from fastapi import HTTPException
from sqlalchemy.exc import IntegrityError

try:
    session.add(user)
    session.commit()
except IntegrityError as exc:
    session.rollback()
    # Log `exc` on the server if useful, without returning it to the client.
    raise HTTPException(status_code=409, detail="That username is already in use")
```

`409 Conflict` communicates that the request conflicts with current stored state. Pick a response that fits the API contract, and keep internal details in protected server logs.

## Use a savepoint for partial recovery

A savepoint lets a larger transaction recover from one optional sub-operation while retaining the surrounding work. This is an advanced tool; use it only when the business rule calls for partial recovery.

```python
with session.begin():
    session.add(parent_record)
    try:
        with session.begin_nested():
            session.add(optional_record)
            session.flush()
    except IntegrityError:
        # The nested transaction was rolled back. The outer work may continue.
        pass
```

`flush()` sends pending SQL within the transaction without committing it. The outer transaction still decides whether the full unit of work commits.

## Keep transaction scope small

Do not hold a transaction open while waiting on a remote service or asking a user for input. Long transactions hold locks and connections, increasing contention. Validate input before opening the transaction where possible, perform related database changes together, then commit promptly.

When using `with session.begin():`, SQLAlchemy commits on successful exit and rolls back if an exception escapes the block:

```python
with session.begin():
    session.add(first_change)
    session.add(second_change)
```

Choose one clear transaction owner for a unit of work. Avoid mixing hidden commits in helper functions with commits in route handlers, because that makes rollback behavior hard to understand.

## Exercises with answers

1. **What does rollback do after a failed write?**  
   **Answer:** It cancels the current transaction's uncommitted changes and returns the session to a usable state.

2. **Why is a pre-insert duplicate check not enough to guarantee uniqueness?**  
   **Answer:** Concurrent requests can both pass the check. The database constraint is the authoritative protection.

3. **Should a response contain the raw `IntegrityError` message?**  
   **Answer:** No. It can reveal SQL, schema details, or sensitive values. Return a stable, safe message and log details privately.

4. **Why keep transactions short?**  
   **Answer:** Long transactions can hold locks and connections, slowing other work.

## Coding challenge: transfer points atomically

Two account rows have `points`. Transfer 10 points from account 1 to account 2. If either account is missing or account 1 lacks enough points, make no change.

**Solution:**

```python
from fastapi import HTTPException


def transfer_points(session, source_id: int, target_id: int, amount: int = 10):
    if amount <= 0:
        raise HTTPException(status_code=400, detail="Amount must be positive")

    try:
        with session.begin():
            source = session.get(Account, source_id)
            target = session.get(Account, target_id)
            if source is None or target is None:
                raise HTTPException(status_code=404, detail="Account not found")
            if source.points < amount:
                raise HTTPException(status_code=409, detail="Not enough points")
            source.points -= amount
            target.points += amount
    except HTTPException:
        raise

    return {"source_id": source_id, "target_id": target_id, "transferred": amount}
```

**Expected behavior:** Both balances change together. If the source is missing, target is missing, or the source balance is insufficient, the transaction rolls back and neither balance changes. In a concurrent financial system, also use suitable row locking or atomic database operations for the chosen database.

## Recap

- Commit a related set of changes together; roll back the whole unit after failure.
- Database constraints handle races that application-side checks cannot prevent.
- Translate expected failures into safe, stable HTTP responses.
- Keep transactions short and make transaction ownership clear.

## References

- [SQLAlchemy session transactions](https://docs.sqlalchemy.org/en/20/orm/session_transaction.html)

# Chapter 098 - Design Reliable Idempotent API Operations

An operation is **idempotent** when repeating the same request has the same intended effect as making it once. Idempotency matters when a client times out after the server completed work: the client may retry without knowing whether the first request succeeded.

HTTP `GET`, `PUT`, and `DELETE` are designed to be idempotent in effect. A `POST` that creates a new record often is not idempotent by default. A payment or order-creation endpoint may need an idempotency key so a retry does not create a duplicate.

## Make state-setting operations repeatable

A route that sets a task to done is naturally idempotent:

```python
@app.put("/tasks/{task_id}/done")
def mark_done(task_id: int, session: Session = Depends(get_session)):
    task = session.get(Task, task_id)
    if task is None:
        raise HTTPException(status_code=404, detail="Task not found")
    task.is_done = True
    session.commit()
    return {"id": task.id, "is_done": task.is_done}
```

Repeating the request keeps the same final state. Compare this with “toggle done,” which changes from true to false on each retry and is not idempotent.

## Use an idempotency key for retryable creation

A client can send a unique key for one logical operation. The server stores the key with the resulting operation and returns the same result when the same key is replayed. A database uniqueness constraint and transaction are important so concurrent duplicate requests cannot both create the operation.

```text
POST /payments
Idempotency-Key: 7b4d...unique-value...

Server transaction:
1. Look up the key in the caller's account scope.
2. If completed, return the recorded result.
3. Otherwise create the payment and record the key and result atomically.
```

Scope the key to the authenticated account and operation. Define how long keys are retained, what happens if the same key is reused with a different request body, and which response is replayed. Do not rely on a process-local dictionary for this in a multi-worker production service.

## Exercises with answers

1. **Why can a client retry a request after a timeout?**  
   **Answer:** The client may not know whether the server completed the first request before the connection failed.

2. **Why is “set done to true” more idempotent than “toggle done”?**  
   **Answer:** Repeating the set operation preserves the same final state; toggling changes it each time.

3. **Where should idempotency keys be stored in a multi-worker app?**  
   **Answer:** In a shared durable store, commonly the database, with a uniqueness constraint and transaction.

4. **What should happen if a key is reused with a different payload?**  
   **Answer:** The API should reject it or apply a clearly documented policy; silently treating it as a new operation can create confusion or duplicates.

## Coding challenge: prevent duplicate request processing

Design the database rule for a payment idempotency record so the same account cannot store the same key twice.

**Solution:**

```python
from sqlalchemy import String, UniqueConstraint
from sqlalchemy.orm import Mapped, mapped_column


class IdempotencyRecord(Base):
    __tablename__ = "idempotency_records"
    __table_args__ = (
        UniqueConstraint("account_id", "key", name="uq_idempotency_account_key"),
    )

    id: Mapped[int] = mapped_column(primary_key=True)
    account_id: Mapped[int] = mapped_column(nullable=False)
    key: Mapped[str] = mapped_column(String(128), nullable=False)
    response_json: Mapped[str] = mapped_column(nullable=False)
```

A payment creation transaction should insert this record and the payment together. If another request races on the same key, the unique constraint prevents a second record; the handler can roll back and read the already stored result.

**Expected behavior:** For one account and key, the database allows at most one idempotency record. Another account may use its own key independently. Add request fingerprinting if the service must detect key reuse with different payloads.

## Recap

- Design retryable operations around the same final state.
- Use durable idempotency keys for non-idempotent actions such as payment creation.
- Scope keys, define expiry, and reject conflicting reuse clearly.
- Enforce uniqueness in the database to handle concurrent retries.

## References

- [HTTP methods and idempotency](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

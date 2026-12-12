# Chapter 078 - Understand async, await, and the Event Loop

Python's `async` and `await` help a program handle work that spends time waiting, such as network or database I/O. The **event loop** schedules asynchronous tasks so another task can run while one is waiting. This is concurrency through cooperative waiting, not automatic parallel execution of Python code.

## Define and await a coroutine

An `async def` function creates a coroutine. Calling it alone does not run it to completion; await it from another async function or run it through an event loop.

```python
import asyncio


async def greet():
    await asyncio.sleep(1)
    return "Hello"


async def main():
    message = await greet()
    print(message)


asyncio.run(main())
```

`asyncio.sleep()` yields control while waiting. In a web server, the framework manages the event loop, so do not call `asyncio.run()` inside a normal route.

## Run independent I/O concurrently

If two network requests do not depend on one another, gather them:

```python
import asyncio


async def fetch_profile():
    await asyncio.sleep(1)
    return "profile"


async def fetch_settings():
    await asyncio.sleep(1)
    return "settings"


async def main():
    profile, settings = await asyncio.gather(
        fetch_profile(),
        fetch_settings(),
    )
    print(profile, settings)


asyncio.run(main())
```

The example waits about one second rather than two because the waits overlap. Real operations must use async-compatible libraries to gain this benefit.

## Blocking work stops the event loop

This is a problem inside `async def`:

```python
import time

async def bad_route():
    time.sleep(3)  # Blocks the event loop.
    return {"done": True}
```

Use asynchronous I/O libraries for network and database operations. For unavoidable blocking I/O or a synchronous function, move the work to a worker thread using an appropriate framework utility, or keep the route synchronous as described in the next chapters. CPU-heavy Python work may need a process worker or external job system.

## `await` means wait for completion

Await an operation when the next step needs its result. If you start background tasks without awaiting or retaining them, exceptions and lifecycle become difficult to manage. FastAPI's `BackgroundTasks` or a dedicated task queue is often a clearer choice for work that should happen after a response.

## Exercises with answers

1. **Does `async def` run its body immediately when called?**  
   **Answer:** It creates a coroutine. The coroutine must be awaited or scheduled to execute.

2. **What does `await` allow the event loop to do during an I/O wait?**  
   **Answer:** Run other ready asynchronous tasks.

3. **Does `asyncio.gather()` make CPU-heavy Python code run in parallel?**  
   **Answer:** No. It coordinates concurrent coroutines; CPU-bound work needs another strategy such as processes.

4. **Why is `time.sleep()` unsafe in an async route?**  
   **Answer:** It blocks the event-loop thread and prevents other async tasks from progressing during the sleep.

## Coding challenge: measure concurrent waits

Write two coroutines that each wait briefly and return a number. Run them together with `asyncio.gather()` and add their results.

**Solution:**

```python
import asyncio


async def value_after_wait(value: int) -> int:
    await asyncio.sleep(0.1)
    return value


async def main() -> None:
    first, second = await asyncio.gather(
        value_after_wait(4),
        value_after_wait(6),
    )
    print(first + second)


asyncio.run(main())
```

**Expected behavior:** The program prints `10`. Both waits overlap because each coroutine yields control during the sleep.

## Recap

- `async def` creates coroutines; `await` lets them cooperate with the event loop.
- Async helps with I/O waits when libraries are async-compatible.
- Blocking calls inside async code stall other tasks.
- CPU-heavy work needs a separate strategy from async I/O.

## References

- [Python asyncio](https://docs.python.org/3/library/asyncio.html)

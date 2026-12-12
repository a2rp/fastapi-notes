# Chapter 089 - Improve Performance and Profile Bottlenecks

Performance work begins with measurement. Making code more complicated before finding the slow operation wastes time and can introduce bugs. Measure response latency, error rate, throughput, database query duration, and resource use under realistic workloads.

## Find the slow section

Use logs or traces to separate time spent in application code, database calls, and external services. A route that appears slow may actually wait on a query or remote API. Add timing around a specific operation when needed:

```python
import logging
from time import perf_counter

logger = logging.getLogger(__name__)


def load_summary(session):
    started = perf_counter()
    result = run_summary_query(session)
    elapsed_ms = (perf_counter() - started) * 1000
    logger.info("Summary query completed", extra={"elapsed_ms": round(elapsed_ms, 2)})
    return result
```

Avoid logging sensitive query parameters or personal data. For sustained observability, use metrics and tracing rather than relying only on individual log lines.

## Common improvements

- Add indexes for frequently filtered or joined columns after examining query plans.
- Avoid N+1 ORM queries by loading relationships deliberately.
- Return only needed fields and use bounded pagination.
- Reuse external HTTP clients and database connections.
- Cache expensive results when freshness and access rules allow it.
- Move long tasks outside request handling when appropriate.
- Tune worker count and connection pools based on measured resource limits.

An index can speed reads but slow writes and consume storage. Add indexes to support real query patterns, then measure the result.

## Profile before and after

A profiler helps locate expensive Python functions. Benchmark with representative input and compare before and after under similar conditions. For load testing, use realistic concurrency and data volume in a safe environment. Do not run aggressive load against production without an approved plan.

## Avoid misleading benchmarks

A local laptop test with a tiny database may not represent production. Warm caches, network distance, data size, worker count, and downstream limits all change results. Track percentiles such as p50 and p95 rather than reporting only an average; a few very slow requests can be hidden by an average.

## Exercises with answers

1. **What should you do before optimizing a route?**  
   **Answer:** Measure and identify the actual bottleneck.

2. **What is an N+1 query problem?**  
   **Answer:** A list query is followed by a separate database query for each returned row to load related data.

3. **Does adding an index always improve performance?**  
   **Answer:** No. It can speed reads but add storage cost and slow writes.

4. **Why inspect p95 latency?**  
   **Answer:** It reveals slower experiences near the tail that an average can hide.

## Coding challenge: record elapsed time

Wrap a call to `compute_report()` with a monotonic timer, log elapsed milliseconds, and return the computed result.

**Solution:**

```python
from time import perf_counter


def timed_report():
    started = perf_counter()
    report = compute_report()
    elapsed_ms = (perf_counter() - started) * 1000
    logger.info("Report computed", extra={"elapsed_ms": round(elapsed_ms, 2)})
    return report
```

**Expected behavior:** The function returns the same report as before and records how long the operation took. The measurement can help decide whether more detailed profiling is justified.

## Recap

- Measure real behavior before changing code.
- Inspect database and external-service time, not only Python functions.
- Use query plans and representative workloads to guide indexes and caching.
- Compare latency percentiles and monitor resource costs after a change.

## References

- [Python profiling](https://docs.python.org/3/library/profile.html)

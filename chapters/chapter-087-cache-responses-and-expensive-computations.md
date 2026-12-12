# Chapter 087 - Cache Responses and Expensive Computations

A cache stores a result so the application can reuse it instead of repeating expensive work. Caching can reduce latency and load, but it introduces freshness and access-control questions. Decide what may be cached, for whom, and for how long.

## Use HTTP cache headers for public data

For data that is safe to share and changes infrequently, an API can set cache headers:

```python
from fastapi import Response


@app.get("/public/catalog")
def public_catalog(response: Response):
    response.headers["Cache-Control"] = "public, max-age=60"
    return {"items": load_catalog()}
```

This allows a shared cache to reuse the response for up to 60 seconds. Do not use `public` for user-specific or sensitive responses. Private data may use `Cache-Control: private` or `no-store`, depending on the privacy requirement.

## Cache computed data with a key and expiration

A server-side cache key must include all inputs that change the result. If a result depends on user permissions, include the relevant user scope or avoid shared caching. Set an expiration so stale entries eventually disappear, and define how updates invalidate or refresh cached data.

```python
# Conceptual cache interface; implementation may use Redis or another store.
async def get_dashboard(user_id: int):
    key = f"dashboard:{user_id}"
    cached = await cache.get(key)
    if cached is not None:
        return cached

    value = await build_dashboard_for_user(user_id)
    await cache.set(key, value, ttl=60)
    return value
```

This pseudocode assumes `cache.get`, `cache.set`, and the dashboard function are async. Use a shared cache when multiple workers must see the same entries. A local in-memory cache is useful for a small process but each worker will have its own copy.

## Avoid cache mistakes

- Do not cache authorization decisions longer than the permission model allows.
- Avoid key collisions between tenants or users.
- Set short expiration for data that changes frequently.
- Add invalidation on writes when stale values would cause a problem.
- Use request coalescing or locks carefully to avoid a cache stampede when many callers miss at once.
- Do not treat a cache as the source of truth for critical records.

## Exercises with answers

1. **What does `max-age=60` mean?**  
   **Answer:** A cache may reuse the response for up to 60 seconds before it is considered stale.

2. **Should a personalized account response use `Cache-Control: public`?**  
   **Answer:** No. That could let shared caches serve one user's data to another.

3. **Why include relevant inputs in a cache key?**  
   **Answer:** So different users, filters, or configurations do not receive the wrong cached result.

4. **Is a cache the authoritative source for important data?**  
   **Answer:** Usually no. The database or domain system remains the source of truth.

## Coding challenge: cache a public category list

Set a 30-second public cache policy on a route that returns public categories.

**Solution:**

```python
@app.get("/categories")
def categories(response: Response):
    response.headers["Cache-Control"] = "public, max-age=30"
    return {"categories": load_public_categories()}
```

**Expected behavior:** Browsers and eligible shared caches may reuse the public response for up to 30 seconds. If the route later becomes personalized, remove the public caching policy and use an appropriate private policy.

## Recap

- Cache data to avoid repeated work, but plan for freshness and invalidation.
- Use HTTP cache headers for responses where client or proxy caching is appropriate.
- Make cache keys include every input and identity that affects the result.
- Keep sensitive or personalized responses out of shared public caches.

## References

- [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)

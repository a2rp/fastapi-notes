# Chapter 010: Design Clear API Paths

## Paths identify resources

A URL path should help a client identify what it is requesting. Prefer nouns that name resources, commonly plural for collections:

```text
/books
/books/24
/books/24/reviews
```

The first path identifies the book collection. The second identifies book 24. The third identifies reviews associated with that book. HTTP methods communicate the action, so `/books/24` can be read with GET, replaced with PUT, partially updated with PATCH, or deleted with DELETE.

Avoid encoding method names into every route:

```text
/getBooks
/createBook
/deleteBook/24
```

Instead, use `GET /books`, `POST /books`, and `DELETE /books/24`. This gives clients one consistent model to learn.

## Use path parameters for identity

A path parameter identifies a particular resource:

```python
@app.get("/books/{book_id}")
def read_book(book_id: int):
    return {"book_id": book_id}
```

A request to `/books/24` supplies `24`. FastAPI converts it to an integer because the function annotation says `int`. If the value cannot be converted, FastAPI returns a validation error instead of calling the function with an invalid integer.

For multiple identifiers, make their relationship clear:

```text
/stores/3/books/24
```

This can mean book 24 within store 3. Do not build extremely deep paths when query parameters or a separate resource make the request clearer.

## Use query parameters for selection and options

Query parameters begin after `?` and can filter, sort, or paginate a collection:

```text
/books?author=Leena&limit=10
/books?sort=title&available=true
```

The resource is still the books collection; the query values refine which books are returned. FastAPI can declare these values as function parameters when they are not part of the path.

## Consistent naming

Choose a convention and apply it consistently:

- Use lowercase path segments and avoid spaces.
- Use plural collection names such as `/authors` and `/orders`.
- Use IDs or stable slugs for individual items.
- Use a nested path only when the parent-child relationship matters.
- Use query parameters for optional filters rather than creating a new path for every combination.
- Avoid exposing database table names or internal implementation details unless they are part of the public API contract.

A route such as `/books/24/reviews?rating=5` is easier to understand than `/findFiveStarReviewsForBook/24`.

## Separate route identity from displayed text

A title may change, but a numeric ID or stable slug should continue to identify the resource. For example, a book with `id=24` can have its title edited without changing its API path. If you use slugs, define what happens when a title changes and whether old slugs continue to work.

## Exercises with solutions

### Exercise 1: Improve an action path

Replace `/showCustomer/31` with a resource-oriented route and method.

**Solution:** `GET /customers/31`.

### Exercise 2: Choose path or query

A client wants the details for book 24. Should `24` be a path parameter or a query parameter?

**Solution:** A path parameter: `/books/24`, because it identifies one specific book.

### Exercise 3: Choose path or query for filtering

A client wants books by a particular author. Give a clear request.

**Solution:** `GET /books?author=Leena`, because author is a collection filter.

### Exercise 4: Check nesting

What relationship does `/orders/8/items` communicate?

**Solution:** It identifies the items that belong to order 8.

## Coding challenge: Design a small library route set

Create an API with routes to list books, read one book, and list books by author. Complete example:

```python
from fastapi import FastAPI

app = FastAPI()
books = [
    {"id": 1, "title": "River Glass", "author": "Leena"},
    {"id": 2, "title": "Blue Orchard", "author": "Mira"},
]

@app.get("/books")
def list_books(author: str | None = None):
    if author is None:
        return books
    return [book for book in books if book["author"].lower() == author.lower()]

@app.get("/books/{book_id}")
def read_book(book_id: int):
    for book in books:
        if book["id"] == book_id:
            return book
    return {"error": "Book not found"}
```

Try `/books`, `/books?author=Leena`, and `/books/2`. **Expected behavior:** the first returns the collection, the second filters it, and the third selects the item with ID 2. This simple example's not-found response will be improved to a real 404 in the error-handling chapters.

## Recap

Use paths to identify resources, HTTP methods to express actions, and query parameters to refine a collection. Consistent paths help clients predict how an API behaves. The next chapter focuses on path parameters and their types.

## References

- [Path operation configuration](https://fastapi.tiangolo.com/tutorial/path-operation-configuration/)

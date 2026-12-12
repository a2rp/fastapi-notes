# Chapter 003: Python Prerequisites for FastAPI

## Learning goals

FastAPI uses normal Python functions, values, classes, and modules. This chapter reviews the Python pieces you will see most often. If you already know them, use the examples as a quick check and move on.

## Variables and common data types

A variable is a name that refers to a value. Python does not require a separate declaration before assignment:

```python
app_name = "Reading List"     # str: text
book_count = 4                 # int: whole number
average_rating = 4.6           # float: decimal number
is_public = True               # bool: True or False
nothing_selected = None        # None: no value is available
```

Use clear names such as `book_count` rather than unclear names like `x`. In Python, `True`, `False`, and `None` are capitalized. Values have types, and operations depend on those types: `"4" + "2"` joins text to make `"42"`, while `4 + 2` adds numbers to make `6`.

## Collections: lists and dictionaries

A list stores items in order and uses zero-based indexes:

```python
colors = ["blue", "green", "gold"]
first_color = colors[0]  # "blue"
colors.append("red")
```

A dictionary stores values under keys, which is useful for representing one object:

```python
book = {"id": 8, "title": "Quiet Rivers", "available": True}
print(book["title"])
```

Check whether a key exists before accessing it when the key might be absent:

```python
if "author" in book:
    print(book["author"])
```

Use `book.get("author")` when a missing key should return `None` rather than raise `KeyError`. Lists and dictionaries often appear in small FastAPI examples, although typed models are safer for larger applications.

## Conditions, loops, and functions

Conditions choose which code runs:

```python
stock = 0
if stock > 0:
    message = "Available"
else:
    message = "Out of stock"
```

A `for` loop repeats work for each item:

```python
for color in ["blue", "green"]:
    print(color)
```

A function packages reusable behavior. Parameters are the inputs; `return` sends a result back to the caller:

```python
def price_with_tax(price: float, tax_rate: float) -> float:
    return price * (1 + tax_rate)

final_price = price_with_tax(10.0, 0.08)  # 10.8
```

`-> float` is a type hint. It explains the expected return type to readers and tools. Python does not enforce every type hint at runtime by itself. FastAPI uses type hints to help interpret request parameters and validate data.

## Classes and imports

A class describes a kind of object. You will meet classes in Pydantic models and the FastAPI application object:

```python
class Book:
    def __init__(self, title: str, pages: int):
        self.title = title
        self.pages = pages

book = Book("Quiet Rivers", 180)
```

An import makes code defined in another module available. For example:

```python
from pathlib import Path

project_folder = Path("my_api")
```

When your project grows, you will import your own route functions and models from separate Python files. A Python file is a module. A folder that groups modules is commonly used as a package.

## Errors and safe conversions

Invalid operations raise exceptions. For example, converting non-numeric text to an integer raises `ValueError`:

```python
try:
    quantity = int("three")
except ValueError:
    quantity = 0
```

Do not catch every exception without reason. Handle the particular failure you understand, and give callers a useful result. In a web API, input validation should usually explain invalid client data instead of letting an unhandled Python exception become a server error.

## Async functions in one minute

An asynchronous function uses `async def` and may pause at `await` while waiting for an asynchronous operation:

```python
async def fetch_label():
    label = await get_label_from_service()
    return label
```

The example assumes `get_label_from_service` is an awaitable function supplied by a library. `await` is not a general way to make any slow function faster. Async is useful when code spends time waiting on compatible network or database operations. You will study it later; ordinary `def` routes are perfectly valid.

## Exercises with solutions

### Exercise 1: Choose the types

What are the types of `"12"`, `12`, `12.0`, `False`, and `None`?

**Solution:** `str`, `int`, `float`, `bool`, and `NoneType`, respectively.

### Exercise 2: Read a list index

What does `names[1]` return for `names = ["Asha", "Ben", "Chao"]`?

**Solution:** `"Ben"`, because list indexes start at zero.

### Exercise 3: Avoid a missing-key error

Write an expression that reads the `email` value from `user` and returns `None` if the key is missing.

**Solution:** `user.get("email")`.

### Exercise 4: Add a type hint

Write a function signature for `double` that accepts an integer and returns an integer.

**Solution:** `def double(value: int) -> int:` followed by `return value * 2` in the function body.

## Coding challenge: Summarize a list of items

Write a function that accepts a list of item dictionaries and returns the number of items that are available. The complete solution is:

```python
def count_available(items: list[dict]) -> int:
    count = 0
    for item in items:
        if item.get("available") is True:
            count += 1
    return count

inventory = [
    {"name": "Pen", "available": True},
    {"name": "Notebook", "available": False},
    {"name": "Eraser", "available": True},
]

print(count_available(inventory))  # 2
```

**Why this works:** The loop visits each dictionary once. `get` safely reads the key, the condition counts only the Boolean value `True`, and the function returns an integer. If the `available` key is missing, that item is not counted.

## Recap

Variables refer to values; lists hold ordered items; dictionaries map keys to values; conditions and loops control repeated work; functions organize behavior; and type hints explain intended data types. These are the building blocks of FastAPI routes and models. Next, prepare an isolated Python project environment.

## References

- [Python tutorial](https://docs.python.org/3/tutorial/)

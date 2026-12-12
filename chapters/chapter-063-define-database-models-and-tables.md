# Chapter 063 - Define Database Models and Tables

A database table stores rows in a structured shape. A **model** is the Python class your application uses to describe that shape. SQLAlchemy maps model attributes to table columns, so Python code can work with objects while the database stores rows.

This chapter continues the SQLAlchemy 2.x style introduced in Chapter 062. It assumes you have installed SQLAlchemy and understand what an engine and session do.

## Create a declarative base

Every model inherits from a base class. SQLAlchemy uses the base's metadata to keep track of mapped tables.

```python
# models.py
from sqlalchemy import Boolean, String, Text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass
```

## Define a table with typed columns

`__tablename__` sets the table name. `Mapped[type]` describes the Python type, while `mapped_column()` supplies database options such as a primary key or maximum string length.

```python
from sqlalchemy import Boolean, String, Text
from sqlalchemy.orm import Mapped, mapped_column


class Article(Base):
    __tablename__ = "articles"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(160), nullable=False)
    body: Mapped[str] = mapped_column(Text, default="", nullable=False)
    is_published: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)
```

The `id` column is a primary key: it identifies each row. `nullable=False` says that a stored value is required. `default=False` provides a Python-side default when SQLAlchemy inserts an object without an explicit value. A database-side default is a separate option and is useful when other programs also write to the table.

## Add constraints and indexes

Constraints ask the database to protect data rules, including when more than one application writes to the database. For example, a unique email should be enforced in the database, not only checked in a route.

```python
from sqlalchemy import String, UniqueConstraint
from sqlalchemy.orm import Mapped, mapped_column


class Account(Base):
    __tablename__ = "accounts"
    __table_args__ = (UniqueConstraint("email", name="uq_accounts_email"),)

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(254), nullable=False)
```

A unique constraint protects the rule even when two requests attempt to insert the same value at nearly the same time. Your route should still handle the resulting integrity error gracefully.

## Create tables for a practice app

Import every model before calling `create_all()`, so its table is present in `Base.metadata`.

```python
# create_tables.py
from database import engine
from models import Base, Article, Account

Base.metadata.create_all(bind=engine)
```

For a tiny learning program, `create_all()` makes missing tables. It does not alter existing tables to match changed models. For a real app whose schema evolves, use versioned migrations; a later chapter explains that workflow.

## Use a model with a session

```python
from sqlalchemy import select
from sqlalchemy.orm import Session
from database import engine
from models import Article

with Session(engine) as session:
    article = Article(title="My first model", body="A row begins as an object.")
    session.add(article)
    session.commit()

    saved = session.scalar(select(Article).where(Article.title == "My first model"))
    print(saved.id, saved.title, saved.is_published)
```

SQLAlchemy builds a parameterized query from the expression. Avoid building SQL by joining user-provided text into a query string.

## Exercises with answers

1. **What does `__tablename__` define?**  
   **Answer:** The name SQLAlchemy uses for the table in the database.

2. **Why use a primary key?**  
   **Answer:** It gives every row a stable identifier that other rows and queries can refer to.

3. **What does `nullable=False` mean?**  
   **Answer:** The database column must have a value for each stored row.

4. **Does `create_all()` update an old table after a model changes?**  
   **Answer:** No. It creates missing tables but does not perform schema migrations.

5. **Why put a unique rule in the database?**  
   **Answer:** A database constraint protects the rule across concurrent requests and all writers, not just one route's check.

## Coding challenge: model a task

Create a `Task` model with an integer primary key, a required title up to 120 characters, a Boolean `is_done` that defaults to false, and an optional description.

**Solution:**

```python
from sqlalchemy import Boolean, String, Text
from sqlalchemy.orm import Mapped, mapped_column


class Task(Base):
    __tablename__ = "tasks"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(120), nullable=False)
    is_done: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False)
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
```

**Expected behavior:** `Task(title="Practice models")` has no explicit ID until inserted and gets the Python-side `is_done` default. A task may omit its description. The table can be created for practice with `Base.metadata.create_all(engine)` after importing `Task`.

## Recap

- A model class maps Python objects to a database table.
- Type annotations and `mapped_column()` describe the data shape.
- Database constraints enforce important rules for every writer.
- `create_all()` is useful for first-time practice schemas; use migrations for schema evolution.

## References

- [SQLAlchemy ORM quick start](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)

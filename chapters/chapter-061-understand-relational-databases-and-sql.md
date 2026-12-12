# Chapter 061: Understand Relational Databases and SQL

## Store related data in tables

A relational database stores structured data in tables. A `books` table might have columns `id`, `title`, and `author_id`. Each row represents one book. A primary key uniquely identifies a row; a foreign key refers to a row in another table.

```text
authors
+----+--------+
| id | name   |
+----+--------+
|  4 | Mira   |

books
+----+----------------+-----------+
| id | title          | author_id |
+----+----------------+-----------+
| 12 | Quiet Rivers   | 4         |
```

Here, `books.author_id` refers to `authors.id`. This relationship avoids repeating the author's details on every book row.

## Use SQL to work with data

A query can retrieve rows:

```sql
SELECT id, title
FROM books
WHERE author_id = 4
ORDER BY title;
```

Insert a row with parameters supplied separately by a database driver or ORM:

```sql
INSERT INTO books (title, author_id)
VALUES (?, ?);
```

The `?` placeholders are illustrative for drivers that use question-mark parameters; other drivers use different placeholder syntax. Always use parameterized queries or an ORM expression. Never build SQL by concatenating user input into a query string; that can enable SQL injection.

## Constraints protect data

A primary key, `NOT NULL`, `UNIQUE`, foreign key, and check constraints make invalid database states harder to create. Application validation is still useful for a friendly error, but the database should enforce critical invariants too because multiple code paths may write to it.

Indexes can speed up lookups and sorting on selected columns. They also consume storage and can slow writes, so add them based on query patterns and measurement. Avoid adding an index to every field automatically.

## Relational design basics

Store each fact in a sensible place, avoid repeating the same data unnecessarily, and model relationships explicitly. Normalization reduces update anomalies, though a read-heavy system may later choose carefully measured denormalization. Keep business meaning clear: an order line can store the price at purchase time, even if the product's current price later changes.

## Exercises with solutions

### Exercise 1: Choose a primary key

What is a good primary key for a book row?

**Solution:** A stable unique identifier such as an integer `id` or UUID.

### Exercise 2: Connect tables

What does `books.author_id` represent?

**Solution:** A foreign key referencing the author's row, commonly `authors.id`.

### Exercise 3: Avoid injection

Why should user input not be concatenated into a SQL query string?

**Solution:** Crafted input could change the meaning of the query and expose or modify data. Use parameterized queries or ORM expressions.

## Coding challenge: Define and query a simple schema

Create an author table and a book table, then query books by author:

```sql
CREATE TABLE authors (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE books (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    author_id INTEGER NOT NULL REFERENCES authors(id)
);

INSERT INTO authors (id, name) VALUES (1, 'Mira');
INSERT INTO books (id, title, author_id) VALUES (10, 'Quiet Rivers', 1);

SELECT books.title, authors.name
FROM books
JOIN authors ON books.author_id = authors.id
WHERE authors.id = 1;
```

**Expected result:** one row: `Quiet Rivers`, `Mira`. The foreign key keeps the relationship explicit; a production database should enable and enforce foreign-key checks.

## Recap

Relational databases use tables, rows, keys, constraints, and SQL to store related information. Parameterize queries, enforce important invariants, and add indexes based on actual access patterns. Next, connect a FastAPI application to a database and manage sessions safely.

## References

- [SQLAlchemy ORM tutorial](https://docs.sqlalchemy.org/en/20/tutorial/)

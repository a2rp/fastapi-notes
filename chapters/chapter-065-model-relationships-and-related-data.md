# Chapter 065 - Model Relationships and Related Data

Relational databases connect rows using keys. A **foreign key** stores the identifier of a related row. SQLAlchemy's `relationship()` gives Python objects a convenient way to navigate that connection.

A common pattern is one author with many articles. Each article belongs to one author, and `articles.author_id` points to `authors.id`.

## Define a one-to-many relationship

```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class Author(Base):
    __tablename__ = "authors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), nullable=False)
    articles: Mapped[list["Article"]] = relationship(back_populates="author")


class Article(Base):
    __tablename__ = "articles"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(160), nullable=False)
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"), nullable=False)
    author: Mapped[Author] = relationship(back_populates="articles")
```

`ForeignKey` defines the database constraint. `relationship()` defines the object navigation. `back_populates` connects the two Python-side attributes. It does not create another database column.

## Create and query related objects

You may assign the object directly; SQLAlchemy sets its foreign key when it flushes the session.

```python
from sqlalchemy import select
from sqlalchemy.orm import Session

with Session(engine) as session:
    author = Author(name="Mina")
    article = Article(title="A first post", author=author)
    session.add(article)
    session.commit()

    saved = session.scalar(select(Article).where(Article.title == "A first post"))
    print(saved.author.name)
```

You can also use the collection from the other direction:

```python
with Session(engine) as session:
    author = session.get(Author, 1)
    if author is not None:
        for article in author.articles:
            print(article.title)
```

## Avoid surprise query loops

Relationships are often loaded when accessed. A loop over many parents can accidentally issue one extra query per parent. For list responses, choose an eager-loading strategy when you know related fields are needed.

```python
from sqlalchemy import select
from sqlalchemy.orm import selectinload

statement = select(Author).options(selectinload(Author.articles))
authors = session.scalars(statement).all()
for author in authors:
    print(author.name, [article.title for article in author.articles])
```

The response schema should intentionally decide whether to include related data. Avoid returning an entire object graph automatically: it can expose fields or create recursive serialization. For example, return an author ID and a list of article summaries rather than nesting author-with-articles and article-with-author indefinitely.

## Many-to-many overview

A many-to-many relation uses an association table. For example, students and courses can have many of each. The association table stores pairs of foreign keys. If the association itself has fields such as enrollment date or grade, model it as its own class instead of a bare table.

## Exercises with answers

1. **Where is the foreign key in the author-article example?**  
   **Answer:** In the `articles` table, the `author_id` column points to `authors.id`.

2. **Does `relationship()` alone add a database column?**  
   **Answer:** No. `ForeignKey` and mapped columns define stored columns; `relationship()` provides object navigation.

3. **Why can reading a relationship inside a large loop be slow?**  
   **Answer:** Lazy loading may issue a separate query for each parent, creating an N+1 query pattern.

4. **What does `selectinload()` help with?**  
   **Answer:** It fetches related rows efficiently for a collection of parent rows, reducing repeated per-parent queries.

## Coding challenge: list articles with author names

Write a query that returns articles and preloads their authors, then produce dictionaries containing each article title and author name.

**Solution:**

```python
from sqlalchemy import select
from sqlalchemy.orm import joinedload

statement = select(Article).options(joinedload(Article.author))
articles = session.scalars(statement).all()
result = [
    {"title": article.title, "author": article.author.name}
    for article in articles
]
```

**Expected behavior:** The result contains one item per article, with its author's name available without issuing a separate lazy query for every item. For a one-to-many collection, `selectinload()` is often a practical choice; for a many-to-one reference like `Article.author`, `joinedload()` can load it with the article query.

## Recap

- Foreign keys define stored relationships between rows.
- `relationship()` connects related Python objects.
- Use eager loading deliberately when building list responses.
- Shape API responses to avoid recursive data and accidental exposure.

## References

- [SQLAlchemy relationship patterns](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html)

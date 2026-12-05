# AccuKnox — AI Security Engineer Trainee Assessment

**Candidate:** Harsh Kumar Jha  
**GitHub:** https://github.com/Harshj00  
**Portfolio:** https://harshjha08.vercel.app/  
**LinkedIn:** https://www.linkedin.com/in/harshgod  
**Resume & Full Doc:** [`HKJResume.pdf`](./HKJResume.pdf) | [`HarshKumarJha.docx`](./HarshKumarJha.docx)

---

## Problem Statement 1

### 1. API Data Retrieval and Local SQLite Storage (Books Dataset)
Fetches book records from a REST API (`title`, `author`, `publication_year`), stores them in a local SQLite database using parameterized queries to prevent SQL injection, and queries/displays the stored records.

```python
import sqlite3
from typing import List, Tuple
import requests

API_URL = "[https://openlibrary.org/search.json?q=artificial+intelligence+security&limit=10](https://openlibrary.org/search.json?q=artificial+intelligence+security&limit=10)"
DB_PATH = "books_catalog.db"


def fetch_books(api_url: str) -> List[Tuple[str, str, int]]:
    response = requests.get(api_url, timeout=10)
    response.raise_for_status()
    payload = response.json()

    books = []
    for item in payload.get("docs", []):
        title = item.get("title", "Unknown Title").strip()
        authors = item.get("author_name", ["Unknown Author"])
        author = ", ".join(authors) if isinstance(authors, list) else str(authors)
        pub_year = item.get("first_publish_year") or 0
        books.append((title, author, int(pub_year)))
    return books


def store_and_display_books(books: List[Tuple[str, str, int]], db_path: str) -> None:
    with sqlite3.connect(db_path) as conn:
        cursor = conn.cursor()
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS books (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                author TEXT NOT NULL,
                publication_year INTEGER,
                UNIQUE(title, author)
            )
        """)
        cursor.executemany(
            "INSERT OR IGNORE INTO books (title, author, publication_year) VALUES (?, ?, ?)",
            books,
        )
        conn.commit()

        cursor.execute(
            "SELECT id, title, author, publication_year FROM books ORDER BY publication_year DESC"
        )
        rows = cursor.fetchall()
        print(f"{'ID':<4} | {'Title':<42} | {'Author':<25} | {'Year':<6}")
        print("-" * 85)
        for row in rows:
            print(f"{row[0]:<4} | {row[1][:40]:<42} | {row[2][:23]:<25} | {row[3]:<6}")


if __name__ == "__main__":
    fetched_books = fetch_books(API_URL)
    store_and_display_books(fetched_books, DB_PATH)

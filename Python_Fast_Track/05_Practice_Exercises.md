# Practice Exercises - Python Fast Track

## Exercise 1: File Processor

Create a script that reads a text file, counts word frequencies, and writes results to a new file.

```python
from collections import Counter
import sys

def process_file(input_file, output_file):
    with open(input_file, 'r') as f:
        words = f.read().lower().split()

    word_freq = Counter(words)

    with open(output_file, 'w') as f:
        for word, count in word_freq.most_common():
            f.write(f"{word}: {count}\n")

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: python script.py input.txt output.txt")
        sys.exit(1)

    process_file(sys.argv[1], sys.argv[2])
```

---

## Exercise 2: REST API Client

Create a GitHub user info fetcher.

```python
import requests
import json

def get_github_user(username):
    url = f"https://api.github.com/users/{username}"
    response = requests.get(url)

    if response.status_code == 200:
        user = response.json()
        return {
            "name": user.get("name"),
            "followers": user.get("followers"),
            "repos": user.get("public_repos"),
            "bio": user.get("bio")
        }
    else:
        return None

if __name__ == "__main__":
    username = input("Enter GitHub username: ")
    user_info = get_github_user(username)

    if user_info:
        print(json.dumps(user_info, indent=2))
    else:
        print("User not found")
```

---

## Exercise 3: CLI Tool with argparse

Create a temperature converter.

```python
import argparse

def celsius_to_fahrenheit(c):
    return (c * 9/5) + 32

def fahrenheit_to_celsius(f):
    return (f - 32) * 5/9

def main():
    parser = argparse.ArgumentParser(description="Temperature Converter")
    parser.add_argument("temperature", type=float, help="Temperature value")
    parser.add_argument("--to", choices=["C", "F"], required=True,
                       help="Convert to Celsius (C) or Fahrenheit (F)")

    args = parser.parse_args()

    if args.to == "F":
        result = celsius_to_fahrenheit(args.temperature)
        print(f"{args.temperature}°C = {result:.2f}°F")
    else:
        result = fahrenheit_to_celsius(args.temperature)
        print(f"{args.temperature}°F = {result:.2f}°C")

if __name__ == "__main__":
    main()
```

---

## Exercise 4: Data Processing with CSV

Read CSV, process data, write results.

```python
import csv
from statistics import mean

def process_sales(input_csv, output_csv):
    sales_by_product = {}

    with open(input_csv, 'r') as f:
        reader = csv.DictReader(f)
        for row in reader:
            product = row['product']
            amount = float(row['amount'])

            if product not in sales_by_product:
                sales_by_product[product] = []
            sales_by_product[product].append(amount)

    with open(output_csv, 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(['Product', 'Total Sales', 'Average Sale'])

        for product, amounts in sales_by_product.items():
            total = sum(amounts)
            avg = mean(amounts)
            writer.writerow([product, f"${total:.2f}", f"${avg:.2f}"])

if __name__ == "__main__":
    process_sales("sales.csv", "summary.csv")
```

---

## Exercise 5: Testing with pytest

Create a module and tests.

**calculator.py:**
```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

**test_calculator.py:**
```python
import pytest
from calculator import add, subtract, multiply, divide

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0

def test_subtract():
    assert subtract(5, 3) == 2
    assert subtract(0, 5) == -5

def test_multiply():
    assert multiply(3, 4) == 12
    assert multiply(-2, 3) == -6

def test_divide():
    assert divide(10, 2) == 5
    assert divide(7, 2) == 3.5

def test_divide_by_zero():
    with pytest.raises(ValueError):
        divide(5, 0)
```

Run: `pytest test_calculator.py -v`

---

## Exercise 6: Web Scraper

Scrape top stories from a news site.

```python
from bs4 import BeautifulSoup
import requests

def scrape_hackernews():
    url = "https://news.ycombinator.com/"
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')

    stories = []
    for story in soup.find_all('span', class_='titleline')[:10]:
        title = story.get_text()
        link = story.find('a').get('href')
        stories.append({"title": title, "link": link})

    return stories

if __name__ == "__main__":
    stories = scrape_hackernews()
    for i, story in enumerate(stories, 1):
        print(f"{i}. {story['title']}")
        print(f"   {story['link']}\n")
```

---

## Exercise 7: Database CRUD Operations

```python
import sqlite3
from contextlib import closing

class UserDB:
    def __init__(self, db_name="users.db"):
        self.db_name = db_name
        self.init_db()

    def init_db(self):
        with closing(sqlite3.connect(self.db_name)) as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS users (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    name TEXT NOT NULL,
                    email TEXT UNIQUE NOT NULL
                )
            """)

    def create_user(self, name, email):
        with closing(sqlite3.connect(self.db_name)) as conn:
            conn.execute("INSERT INTO users (name, email) VALUES (?, ?)",
                        (name, email))
            conn.commit()

    def get_all_users(self):
        with closing(sqlite3.connect(self.db_name)) as conn:
            cursor = conn.execute("SELECT * FROM users")
            return cursor.fetchall()

    def delete_user(self, user_id):
        with closing(sqlite3.connect(self.db_name)) as conn:
            conn.execute("DELETE FROM users WHERE id = ?", (user_id,))
            conn.commit()

# Usage
db = UserDB()
db.create_user("Alice", "alice@example.com")
db.create_user("Bob", "bob@example.com")
print(db.get_all_users())
```

---

## Exercise 8: Async Programming

Fetch multiple URLs concurrently.

```python
import asyncio
import aiohttp

async def fetch_url(session, url):
    async with session.get(url) as response:
        return await response.text()

async def fetch_all(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
        return results

if __name__ == "__main__":
    urls = [
        "https://api.github.com/users/python",
        "https://api.github.com/users/django",
        "https://api.github.com/users/flask"
    ]

    results = asyncio.run(fetch_all(urls))
    for i, result in enumerate(results, 1):
        print(f"Response {i}: {len(result)} bytes")
```

---

## Exercise 9: Decorator Pattern

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.2f}s")
        return result
    return wrapper

def cache(func):
    cached_results = {}

    @wraps(func)
    def wrapper(*args):
        if args in cached_results:
            print(f"Cache hit for {args}")
            return cached_results[args]
        result = func(*args)
        cached_results[args] = result
        return result
    return wrapper

@timer
@cache
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Usage
print(fibonacci(35))
print(fibonacci(35))  # Uses cache
```

---

## Exercise 10: Context Manager

```python
from contextlib import contextmanager
import time

@contextmanager
def timer_context(name):
    start = time.time()
    print(f"Starting {name}...")
    yield
    end = time.time()
    print(f"{name} completed in {end - start:.2f}s")

# Usage
with timer_context("Data processing"):
    time.sleep(2)
    print("Processing data...")
```

---

## Challenge Projects

1. **Build a CLI tool** using argparse and requests to fetch and display data
2. **Create a web scraper** that saves results to CSV or JSON
3. **Build a REST API** using Flask or FastAPI
4. **Automate a workflow** (e.g., file organization, email sending)
5. **Data analysis tool** that reads CSV, performs calculations, generates reports
6. **Testing framework** for an existing project with good coverage

---

Keep practicing! The best way to learn Python is by building real projects.

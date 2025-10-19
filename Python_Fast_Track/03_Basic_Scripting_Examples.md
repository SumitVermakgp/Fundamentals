# Python Scripting Examples - Practical Use Cases

## File Operations

### Read and Process Text File

```python
# Read file line by line
with open("data.txt", "r") as f:
    for line in f:
        processed = line.strip().upper()
        print(processed)

# Read entire file
with open("data.txt", "r") as f:
    content = f.read()
    words = content.split()
    print(f"Word count: {len(words)}")
```

### CSV Processing

```python
import csv

# Read CSV
with open("data.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(f"{row['name']}: {row['age']}")

# Write CSV
data = [
    {"name": "Alice", "age": 25},
    {"name": "Bob", "age": 30}
]

with open("output.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerows(data)
```

### JSON Processing

```python
import json

# Read JSON
with open("data.json", "r") as f:
    data = json.load(f)
    print(data["users"][0]["name"])

# Write JSON
data = {
    "users": [
        {"name": "Alice", "age": 25},
        {"name": "Bob", "age": 30}
    ]
}

with open("output.json", "w") as f:
    json.dump(data, f, indent=2)
```

---

## Web Scraping

### HTTP Requests

```python
import requests

# GET request
response = requests.get("https://api.github.com/users/python")
if response.status_code == 200:
    data = response.json()
    print(f"Name: {data['name']}")
    print(f"Followers: {data['followers']}")

# POST request
payload = {"username": "alice", "password": "secret"}
response = requests.post("https://api.example.com/login", json=payload)
```

### HTML Parsing with BeautifulSoup

```python
from bs4 import BeautifulSoup
import requests

response = requests.get("https://example.com")
soup = BeautifulSoup(response.content, "html.parser")

# Find elements
title = soup.find("title").text
links = soup.find_all("a")

for link in links:
    print(f"{link.text}: {link.get('href')}")
```

---

## Command-Line Arguments

### Using argparse

```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="Process some files")
    parser.add_argument("input", help="Input file")
    parser.add_argument("-o", "--output", help="Output file")
    parser.add_argument("-v", "--verbose", action="store_true")
    parser.add_argument("-n", "--number", type=int, default=10)

    args = parser.parse_args()

    if args.verbose:
        print(f"Processing {args.input}")

    # Process file...
    print(f"Number: {args.number}")

if __name__ == "__main__":
    main()
```

---

## Database Operations

### SQLite

```python
import sqlite3

# Connect to database
conn = sqlite3.connect("database.db")
cursor = conn.cursor()

# Create table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY,
        name TEXT NOT NULL,
        age INTEGER
    )
""")

# Insert data
cursor.execute("INSERT INTO users (name, age) VALUES (?, ?)", ("Alice", 25))
conn.commit()

# Query data
cursor.execute("SELECT * FROM users")
for row in cursor.fetchall():
    print(f"ID: {row[0]}, Name: {row[1]}, Age: {row[2]}")

conn.close()
```

---

## Automation Examples

### Batch File Renaming

```python
from pathlib import Path

directory = Path("./photos")
for i, file in enumerate(directory.glob("*.jpg"), 1):
    new_name = f"photo_{i:03d}.jpg"
    file.rename(directory / new_name)
    print(f"Renamed {file.name} to {new_name}")
```

### Email Sending

```python
import smtplib
from email.mime.text import MIMEText

msg = MIMEText("This is the email body")
msg["Subject"] = "Automated Email"
msg["From"] = "sender@example.com"
msg["To"] = "recipient@example.com"

with smtplib.SMTP("smtp.gmail.com", 587) as server:
    server.starttls()
    server.login("your_email@gmail.com", "your_password")
    server.send_message(msg)
```

---

## More Examples in Practice Exercises!

See `05_Practice_Exercises.md` for complete working scripts.

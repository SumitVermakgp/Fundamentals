# Python Syntax Crash Course - Fast Track for Developers

## Introduction

This guide assumes you already know programming concepts (variables, loops, functions, OOP) from other languages. We'll focus on Python-specific syntax and idioms to get you productive quickly.

**Philosophy:** Python emphasizes readability and simplicity. "There should be one-- and preferably only one --obvious way to do it."

---

## Quick Setup

```bash
# Check Python version
python3 --version

# Install Python (if needed)
# macOS: brew install python3
# Ubuntu: sudo apt install python3
# Windows: Download from python.org

# Run Python REPL
python3

# Run a script
python3 script.py

# Install packages
pip3 install package_name
```

---

## Basic Syntax

### Hello World

```python
print("Hello, World!")
```

No semicolons, no main function required (though you can use `if __name__ == "__main__":`).

### Comments

```python
# Single-line comment

"""
Multi-line comment
or docstring
"""

def function():
    """This is a docstring - used for documentation"""
    pass
```

### Indentation (Critical!)

Python uses **indentation** for blocks (not braces):

```python
if condition:
    # 4 spaces (not tabs!)
    do_something()
    do_another_thing()
else:
    do_something_else()
```

**Configure your editor to use 4 spaces for tabs.**

---

## Variables and Data Types

### Variable Assignment

```python
# No type declaration needed (duck typing)
x = 5                    # int
name = "Alice"           # str
price = 19.99            # float
is_active = True         # bool (capital T/F)
nothing = None           # None (like null)

# Multiple assignment
a, b, c = 1, 2, 3
x = y = z = 0

# Swap variables (Python idiom)
a, b = b, a
```

### Naming Conventions

```python
# snake_case for variables and functions
user_name = "Bob"
def calculate_total(): pass

# PascalCase for classes
class UserAccount: pass

# UPPERCASE for constants
MAX_SIZE = 100
API_KEY = "secret"

# _private (convention, not enforced)
_internal_var = 42
```

### Type Hints (Python 3.5+)

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

age: int = 25
prices: list[float] = [19.99, 29.99]
user_data: dict[str, int] = {"age": 25}
```

Type hints are optional but recommended for clarity.

---

## Data Types

### Strings

```python
# Single or double quotes
s1 = 'single'
s2 = "double"

# Multi-line strings
multi = """Line 1
Line 2
Line 3"""

# f-strings (Python 3.6+) - PREFERRED
name = "Alice"
age = 25
print(f"{name} is {age} years old")
print(f"Next year: {age + 1}")

# String methods
"hello".upper()              # "HELLO"
"HELLO".lower()              # "hello"
"hello world".split()        # ["hello", "world"]
", ".join(["a", "b", "c"])   # "a, b, c"
"hello".startswith("he")     # True
"  trim  ".strip()           # "trim"

# String slicing
s = "Python"
s[0]      # "P"
s[-1]     # "n" (last char)
s[0:3]    # "Pyt" (0 to 3, exclusive)
s[:3]     # "Pyt" (from start)
s[3:]     # "hon" (to end)
s[::-1]   # "nohtyP" (reverse)
```

### Numbers

```python
# Integers (arbitrary precision)
big_num = 123456789012345678901234567890

# Floats
pi = 3.14159

# Complex numbers
c = 3 + 4j

# Operations
10 / 3    # 3.333... (float division)
10 // 3   # 3 (integer division)
10 % 3    # 1 (modulo)
2 ** 8    # 256 (power)

# Underscore separator (Python 3.6+)
million = 1_000_000
```

### Booleans

```python
# Capitalized True/False
is_valid = True
is_empty = False

# Falsy values: False, None, 0, "", [], {}, ()
# Everything else is truthy

if []:  # False (empty list)
    pass

if [1, 2]:  # True (non-empty list)
    pass
```

---

## Collections

### Lists (mutable, ordered)

```python
# Creation
numbers = [1, 2, 3, 4, 5]
mixed = [1, "two", 3.0, True]
empty = []

# Access
numbers[0]       # 1
numbers[-1]      # 5 (last element)
numbers[1:3]     # [2, 3] (slicing)

# Modification
numbers.append(6)           # Add to end
numbers.insert(0, 0)        # Insert at index
numbers.extend([7, 8])      # Add multiple
numbers.remove(3)           # Remove first occurrence
popped = numbers.pop()      # Remove and return last
del numbers[0]              # Delete by index
numbers.clear()             # Remove all

# List comprehension (powerful!)
squares = [x**2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]

# Sorting
numbers.sort()              # In-place
sorted_nums = sorted(numbers)  # Returns new list
```

### Tuples (immutable, ordered)

```python
# Creation (parentheses optional)
point = (10, 20)
rgb = 255, 0, 0

# Unpacking
x, y = point
r, g, b = rgb

# Single element tuple (note the comma)
single = (42,)

# Use cases: immutable data, multiple return values
def get_user():
    return "Alice", 25, "alice@example.com"

name, age, email = get_user()
```

### Dictionaries (key-value, unordered in <3.7, ordered in >=3.7)

```python
# Creation
user = {
    "name": "Alice",
    "age": 25,
    "email": "alice@example.com"
}

# Or using dict()
user = dict(name="Alice", age=25)

# Access
user["name"]                    # "Alice"
user.get("phone", "N/A")        # Get with default

# Modification
user["age"] = 26                # Update
user["phone"] = "555-1234"      # Add new key
del user["email"]               # Delete key
user.pop("age")                 # Remove and return

# Methods
user.keys()                     # dict_keys(["name", "phone"])
user.values()                   # dict_values(["Alice", "555-1234"])
user.items()                    # dict_items([("name", "Alice"), ...])

# Dictionary comprehension
squares = {x: x**2 for x in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

### Sets (unique, unordered)

```python
# Creation
numbers = {1, 2, 3, 4, 5}
empty_set = set()  # Note: {} creates an empty dict!

# Operations
numbers.add(6)
numbers.remove(3)
numbers.discard(10)  # No error if not exists

# Set operations
a = {1, 2, 3}
b = {3, 4, 5}
a | b    # {1, 2, 3, 4, 5} (union)
a & b    # {3} (intersection)
a - b    # {1, 2} (difference)
a ^ b    # {1, 2, 4, 5} (symmetric difference)

# Set comprehension
evens = {x for x in range(10) if x % 2 == 0}
```

---

## Control Flow

### If/Elif/Else

```python
if condition:
    do_something()
elif other_condition:
    do_something_else()
else:
    do_default()

# Ternary operator
value = "yes" if condition else "no"

# Walrus operator (Python 3.8+)
if (n := len(data)) > 10:
    print(f"List is too long ({n} elements)")
```

### For Loops

```python
# Iterate over sequence
for item in [1, 2, 3]:
    print(item)

# Range
for i in range(10):        # 0 to 9
    pass

for i in range(5, 10):     # 5 to 9
    pass

for i in range(0, 10, 2):  # 0, 2, 4, 6, 8
    pass

# Enumerate (get index and value)
for index, value in enumerate(['a', 'b', 'c']):
    print(f"{index}: {value}")

# Iterate over dict
for key in user:                    # Keys
    pass

for key, value in user.items():     # Key-value pairs
    pass

# Zip (iterate multiple sequences)
names = ["Alice", "Bob"]
ages = [25, 30]
for name, age in zip(names, ages):
    print(f"{name} is {age}")
```

### While Loops

```python
while condition:
    do_something()

# Break and continue
while True:
    value = input("Enter 'quit' to exit: ")
    if value == "quit":
        break
    if value == "skip":
        continue
    process(value)
```

### Match Statement (Python 3.10+)

```python
match value:
    case 1:
        print("One")
    case 2 | 3:
        print("Two or Three")
    case _:
        print("Default")

# Pattern matching
match point:
    case (0, 0):
        print("Origin")
    case (x, 0):
        print(f"On X-axis at {x}")
    case (0, y):
        print(f"On Y-axis at {y}")
    case (x, y):
        print(f"Point at ({x}, {y})")
```

---

## Functions

### Basic Function

```python
def greet(name):
    return f"Hello, {name}"

result = greet("Alice")
```

### Default Arguments

```python
def power(base, exponent=2):
    return base ** exponent

power(3)       # 9
power(3, 3)    # 27
```

### Keyword Arguments

```python
def create_user(name, age, email):
    pass

# Positional
create_user("Alice", 25, "alice@example.com")

# Keyword (can be in any order)
create_user(email="alice@example.com", name="Alice", age=25)

# Mixed
create_user("Alice", age=25, email="alice@example.com")
```

### *args and **kwargs

```python
def sum_all(*args):
    """Accept any number of arguments"""
    return sum(args)

sum_all(1, 2, 3, 4)  # 10

def config(**kwargs):
    """Accept any number of keyword arguments"""
    for key, value in kwargs.items():
        print(f"{key} = {value}")

config(host="localhost", port=8000, debug=True)
```

### Lambda Functions

```python
# Anonymous functions
square = lambda x: x ** 2
add = lambda x, y: x + y

# Often used with map, filter, sorted
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
sorted_by_length = sorted(words, key=lambda w: len(w))
```

### Decorators

```python
def timer(func):
    def wrapper(*args, **kwargs):
        import time
        start = time.time()
        result = func(*args, **kwargs)
        print(f"Took {time.time() - start:.2f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(2)

# Equivalent to:
# slow_function = timer(slow_function)
```

---

## Object-Oriented Programming

### Classes

```python
class Person:
    """A simple Person class"""

    # Class variable (shared by all instances)
    species = "Homo sapiens"

    def __init__(self, name, age):
        """Constructor"""
        self.name = name      # Instance variable
        self.age = age

    def greet(self):
        """Instance method"""
        return f"Hello, I'm {self.name}"

    def __str__(self):
        """String representation"""
        return f"Person({self.name}, {self.age})"

    def __repr__(self):
        """Official representation (for debugging)"""
        return f"Person(name='{self.name}', age={self.age})"

# Usage
person = Person("Alice", 25)
print(person.greet())
print(person)
```

### Inheritance

```python
class Employee(Person):
    def __init__(self, name, age, employee_id):
        super().__init__(name, age)  # Call parent constructor
        self.employee_id = employee_id

    def greet(self):
        """Override parent method"""
        return f"Hello, I'm {self.name}, employee #{self.employee_id}"

emp = Employee("Bob", 30, "E123")
```

### Properties

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        """Getter"""
        return self._radius

    @radius.setter
    def radius(self, value):
        """Setter"""
        if value < 0:
            raise ValueError("Radius cannot be negative")
        self._radius = value

    @property
    def area(self):
        """Computed property"""
        return 3.14159 * self._radius ** 2

circle = Circle(5)
print(circle.area)    # Use like an attribute
circle.radius = 10    # Setter called
```

### Dataclasses (Python 3.7+)

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

# Automatically generates __init__, __repr__, __eq__
p1 = Point(1, 2)
p2 = Point(1, 2)
print(p1 == p2)  # True
```

---

## Exception Handling

```python
# Try/except
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
else:
    print("No error occurred")
finally:
    print("Always executed")

# Raising exceptions
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age

# Custom exceptions
class InvalidUserError(Exception):
    pass

raise InvalidUserError("User data is invalid")
```

---

## File I/O

### Reading Files

```python
# Best practice: use context manager (auto-closes)
with open("file.txt", "r") as f:
    content = f.read()              # Read entire file
    # or
    lines = f.readlines()           # Read as list of lines
    # or
    for line in f:                  # Iterate line by line
        process(line)

# Reading JSON
import json
with open("data.json", "r") as f:
    data = json.load(f)

# Reading CSV
import csv
with open("data.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```

### Writing Files

```python
# Write (overwrites)
with open("output.txt", "w") as f:
    f.write("Hello, World!\n")
    f.writelines(["Line 1\n", "Line 2\n"])

# Append
with open("output.txt", "a") as f:
    f.write("Appended line\n")

# Writing JSON
import json
data = {"name": "Alice", "age": 25}
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)

# Writing CSV
import csv
with open("data.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["Name", "Age"])
    writer.writerow(["Alice", 25])
```

---

## Modules and Packages

### Importing

```python
# Import entire module
import math
print(math.sqrt(16))

# Import specific items
from math import sqrt, pi
print(sqrt(16))

# Import with alias
import numpy as np
import pandas as pd

# Import all (discouraged)
from math import *

# Relative imports (within packages)
from .module import function
from ..package import Class
```

### Creating Modules

```python
# mymodule.py
def greet(name):
    return f"Hello, {name}"

PI = 3.14159

# main.py
import mymodule
print(mymodule.greet("Alice"))
print(mymodule.PI)
```

### Packages

```
mypackage/
    __init__.py
    module1.py
    module2.py
    subpackage/
        __init__.py
        module3.py
```

```python
# Import from package
from mypackage import module1
from mypackage.subpackage import module3
```

---

## Common Patterns and Idioms

### List Comprehensions

```python
# Instead of:
squares = []
for x in range(10):
    squares.append(x**2)

# Write:
squares = [x**2 for x in range(10)]

# With condition
evens = [x for x in range(20) if x % 2 == 0]

# Nested
matrix = [[i*j for j in range(3)] for i in range(3)]
```

### Generator Expressions

```python
# Like list comprehension but lazy (memory efficient)
squares_gen = (x**2 for x in range(1000000))

# Use with sum, max, etc.
total = sum(x**2 for x in range(1000))
```

### Context Managers

```python
# Using with statement
with open("file.txt") as f:
    data = f.read()

# Create your own
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    yield
    print(f"Elapsed: {time.time() - start:.2f}s")

with timer():
    # Your code here
    time.sleep(1)
```

### Unpacking

```python
# Lists
a, b, c = [1, 2, 3]
first, *rest = [1, 2, 3, 4, 5]  # first=1, rest=[2,3,4,5]
*beginning, last = [1, 2, 3, 4]  # beginning=[1,2,3], last=4

# Dictionaries (Python 3.5+)
user = {"name": "Alice", "age": 25}
admin = {**user, "role": "admin"}  # Merge dicts
```

### Enumerate and Zip

```python
# Enumerate: get index and value
for i, value in enumerate(['a', 'b', 'c']):
    print(f"{i}: {value}")

# Zip: combine sequences
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]
for name, age in zip(names, ages):
    print(f"{name} is {age}")

# Unzip
pairs = [(1, 'a'), (2, 'b'), (3, 'c')]
numbers, letters = zip(*pairs)
```

---

## Standard Library Highlights

### Useful Built-in Functions

```python
# Type conversions
int("42")         # 42
float("3.14")     # 3.14
str(42)           # "42"
list("abc")       # ['a', 'b', 'c']

# Math
abs(-5)           # 5
max(1, 5, 3)      # 5
min(1, 5, 3)      # 1
sum([1, 2, 3])    # 6
round(3.14159, 2) # 3.14

# Sequences
len([1, 2, 3])    # 3
sorted([3, 1, 2]) # [1, 2, 3]
reversed([1, 2, 3]) # [3, 2, 1]
enumerate(['a', 'b'])
zip([1, 2], ['a', 'b'])

# Type checking
isinstance(5, int)       # True
type(5)                  # <class 'int'>
```

### Collections Module

```python
from collections import Counter, defaultdict, namedtuple

# Counter: count occurrences
words = ["apple", "banana", "apple", "cherry"]
counter = Counter(words)
print(counter["apple"])  # 2

# defaultdict: dict with default value
d = defaultdict(list)
d["key"].append(1)  # No KeyError

# namedtuple: tuple with named fields
Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
print(p.x, p.y)
```

### Datetime

```python
from datetime import datetime, timedelta

# Current time
now = datetime.now()
print(now)

# Create datetime
dt = datetime(2024, 1, 15, 10, 30)

# Formatting
print(dt.strftime("%Y-%m-%d %H:%M:%S"))

# Arithmetic
tomorrow = now + timedelta(days=1)
```

### Pathlib (better than os.path)

```python
from pathlib import Path

# Create path
path = Path("data/file.txt")

# Check existence
if path.exists():
    pass

# Read/write
text = path.read_text()
path.write_text("Hello")

# Navigate
parent = path.parent
name = path.name
stem = path.stem          # filename without extension
suffix = path.suffix      # extension

# Iterate directory
for file in Path(".").glob("*.py"):
    print(file)
```

---

## Virtual Environments

```bash
# Create virtual environment
python3 -m venv venv

# Activate
source venv/bin/activate    # macOS/Linux
venv\Scripts\activate       # Windows

# Deactivate
deactivate

# Install packages
pip install requests pandas numpy

# Save dependencies
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt
```

---

## Testing (pytest)

```bash
pip install pytest
```

```python
# test_math.py
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0

def test_add_strings():
    assert add("Hello, ", "World!") == "Hello, World!"
```

```bash
pytest test_math.py
```

---

## Python vs Other Languages Quick Reference

### Coming from JavaScript

```python
# JS: const/let x = 5
# Python:
x = 5

# JS: function greet(name) { return `Hello, ${name}`; }
# Python:
def greet(name):
    return f"Hello, {name}"

# JS: const arr = [1, 2, 3].map(x => x ** 2)
# Python:
arr = [x**2 for x in [1, 2, 3]]

# JS: const obj = { name: "Alice", age: 25 }
# Python:
obj = {"name": "Alice", "age": 25}

# JS: class Person { constructor(name) { this.name = name; } }
# Python:
class Person:
    def __init__(self, name):
        self.name = name
```

### Coming from Java/C#

```python
# Java: public class Person { }
# Python: (no access modifiers)
class Person:
    pass

# Java: List<String> names = new ArrayList<>();
# Python:
names = []

# Java: for (int i = 0; i < 10; i++)
# Python:
for i in range(10):

# Java: try { } catch (Exception e) { }
# Python:
try:
    pass
except Exception as e:
    pass
```

---

## Key Takeaways

1. **Indentation matters** - use 4 spaces
2. **Everything is an object** - even functions and classes
3. **Duck typing** - "If it walks like a duck and quacks like a duck..."
4. **List comprehensions** - powerful and Pythonic
5. **Use `with` for resources** - files, connections, etc.
6. **Embrace `None`** - it's not null, it's None
7. **Follow PEP 8** - Python style guide
8. **"Explicit is better than implicit"** - from Zen of Python

```python
import this  # Read the Zen of Python
```

---

## Next Steps

1. Read [PEP 8 Style Guide](https://pep8.org/)
2. Explore the [Python Standard Library](https://docs.python.org/3/library/)
3. Learn popular frameworks (Django, Flask, FastAPI)
4. Dive into data science (NumPy, Pandas, Matplotlib)
5. Practice with real projects

Happy Python coding!

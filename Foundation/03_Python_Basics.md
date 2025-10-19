# Python Basics - Your First Steps in Programming

## What is Python?

Python is a programming language created by Guido van Rossum in 1991. It's designed to be easy to read and write, making it perfect for beginners.

### Why Python?

- **Easy to Learn:** Reads almost like English
- **Powerful:** Can do everything from simple scripts to complex AI
- **Popular:** Huge community, tons of resources and libraries
- **Versatile:** Web development, data science, automation, AI, games, and more
- **In-Demand:** Many companies use Python

---

## Installing Python

### Check if Python is Already Installed

Open your terminal and type:

```bash
python --version
# or try
python3 --version
```

If you see something like `Python 3.11.5`, you're good to go!
If not, follow the installation steps below.

---

### Installing Python - macOS

**Method 1: Official Installer (Recommended)**

1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Click "Download Python 3.x.x" (latest version)
3. Open the downloaded `.pkg` file
4. Follow the installation wizard
5. Make sure to check "Add Python to PATH"

**Method 2: Using Homebrew** (if you have Homebrew installed)

```bash
brew install python3
```

**Verify Installation:**
```bash
python3 --version
```

---

### Installing Python - Windows

1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Click "Download Python 3.x.x" (latest version)
3. Run the downloaded `.exe` file
4. **IMPORTANT:** Check the box "Add Python to PATH"
5. Click "Install Now"
6. Wait for installation to complete

**Verify Installation:**
Open Command Prompt or PowerShell:
```bash
python --version
```

---

### Installing Python - Linux (Ubuntu/Debian)

Python 3 is usually pre-installed. If not:

```bash
sudo apt update
sudo apt install python3 python3-pip
```

**Verify Installation:**
```bash
python3 --version
```

---

## Running Your First Python Program

### Method 1: Interactive Python (REPL)

Open your terminal and type:

```bash
python3
```

You'll see something like:
```
Python 3.11.5 (main, Sep 11 2023, 13:54:46)
[GCC 11.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

The `>>>` means Python is ready for your commands!

**Try this:**
```python
>>> print("Hello, World!")
Hello, World!

>>> 2 + 2
4

>>> name = "Alice"
>>> print("Hello, " + name)
Hello, Alice
```

**To exit:** Type `exit()` or press `Ctrl+D` (Mac/Linux) or `Ctrl+Z` then Enter (Windows)

---

### Method 2: Running Python Files

This is how you'll usually work with Python.

**Step 1: Create a Python file**

Using terminal:
```bash
# Navigate to Desktop
cd Desktop

# Create a file
touch hello.py          # Mac/Linux
# or
New-Item hello.py       # Windows PowerShell
```

**Step 2: Write some code**

Open `hello.py` in any text editor and add:

```python
print("Hello, World!")
print("My first Python program!")
```

**Step 3: Run the file**

In terminal:
```bash
python3 hello.py        # Mac/Linux
# or
python hello.py         # Windows
```

**Output:**
```
Hello, World!
My first Python program!
```

Congratulations! You just wrote and ran your first Python program!

---

## Python Basics - The Building Blocks

### 1. Print Statements

Display text or values:

```python
print("Hello!")
print(42)
print("I am", 25, "years old")
```

**Output:**
```
Hello!
42
I am 25 years old
```

---

### 2. Comments

Notes in your code that Python ignores:

```python
# This is a comment - Python won't run this

print("This will run")  # Comment after code

"""
This is a multi-line comment
You can write multiple lines
"""
```

Use comments to explain what your code does!

---

### 3. Variables

Store data in named boxes:

```python
# Numbers
age = 25
price = 19.99

# Text (strings)
name = "Alice"
city = "New York"

# True/False (booleans)
is_student = True
has_license = False

# Using variables
print(name)                    # Output: Alice
print("My age is", age)        # Output: My age is 25
```

**Variable Naming Rules:**
- Use lowercase with underscores: `my_variable`
- Start with letter or underscore, not a number
- No spaces or special characters (except `_`)
- Case-sensitive: `Name` and `name` are different

**Good names:**
```python
user_name = "Bob"
total_price = 100
is_valid = True
```

**Bad names:**
```python
x = "Bob"              # Not descriptive
2fast = 100            # Starts with number (ERROR)
user-name = "Bob"      # Hyphens not allowed (ERROR)
```

---

### 4. Data Types

#### Strings (Text)

```python
message = "Hello, World!"
name = 'Alice'                 # Single or double quotes

# String operations
greeting = "Hello"
full_greeting = greeting + " World!"    # Concatenation
print(full_greeting)                     # Output: Hello World!

# String methods
text = "python programming"
print(text.upper())            # Output: PYTHON PROGRAMMING
print(text.capitalize())       # Output: Python programming
print(text.title())            # Output: Python Programming
print(len(text))               # Output: 18 (length)
```

#### Numbers

```python
# Integers (whole numbers)
age = 25
year = 2024
negative = -10

# Floats (decimals)
price = 19.99
temperature = -3.5
pi = 3.14159

# Math operations
x = 10
y = 3

print(x + y)     # 13   Addition
print(x - y)     # 7    Subtraction
print(x * y)     # 30   Multiplication
print(x / y)     # 3.33 Division
print(x // y)    # 3    Integer division
print(x % y)     # 1    Modulo (remainder)
print(x ** y)    # 1000 Power (10³)
```

#### Booleans

```python
is_student = True
is_adult = False

# Comparison operators return booleans
print(5 > 3)         # True
print(10 == 10)      # True (equal to)
print(5 != 3)        # True (not equal to)
print(7 < 4)         # False
```

---

### 5. Getting User Input

Ask the user for information:

```python
name = input("What is your name? ")
print("Hello, " + name + "!")

age = input("How old are you? ")
print("You are " + age + " years old")
```

**Important:** `input()` always returns a string!

**Converting input to numbers:**
```python
age = input("Enter your age: ")
age = int(age)              # Convert to integer
print("Next year you'll be", age + 1)

price = input("Enter price: ")
price = float(price)        # Convert to decimal
print("With tax:", price * 1.1)
```

**Better way (convert directly):**
```python
age = int(input("Enter your age: "))
price = float(input("Enter price: "))
```

---

### 6. If Statements (Decision Making)

Make your program make decisions:

```python
age = int(input("Enter your age: "))

if age >= 18:
    print("You are an adult")
else:
    print("You are a minor")
```

**Multiple conditions:**
```python
score = int(input("Enter your score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

**Logical operators:**
```python
age = 25
has_license = True

# AND - both must be true
if age >= 18 and has_license:
    print("You can drive")

# OR - at least one must be true
day = "Saturday"
if day == "Saturday" or day == "Sunday":
    print("It's the weekend!")

# NOT - reverse the condition
is_raining = False
if not is_raining:
    print("You don't need an umbrella")
```

---

### 7. Loops (Repetition)

#### For Loops

Repeat a specific number of times:

```python
# Print numbers 0 to 4
for i in range(5):
    print(i)

# Output:
# 0
# 1
# 2
# 3
# 4
```

**Range options:**
```python
range(5)           # 0, 1, 2, 3, 4
range(1, 6)        # 1, 2, 3, 4, 5
range(0, 10, 2)    # 0, 2, 4, 6, 8  (step by 2)
```

**Practical example:**
```python
# Print "Hello" 3 times
for i in range(3):
    print("Hello")

# Count from 1 to 10
for num in range(1, 11):
    print(num)

# Multiplication table
number = 5
for i in range(1, 11):
    print(f"{number} x {i} = {number * i}")
```

#### While Loops

Repeat while a condition is true:

```python
count = 0
while count < 5:
    print(count)
    count = count + 1    # or: count += 1
```

**Practical example:**
```python
password = ""
while password != "secret":
    password = input("Enter password: ")
print("Access granted!")
```

**Be careful of infinite loops!**
```python
# BAD - This will run forever!
while True:
    print("This will never stop!")
    # Add a break condition!
```

---

### 8. Lists (Collections)

Store multiple items in one variable:

```python
# Create a list
fruits = ["apple", "banana", "orange"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]

# Access items (indexing starts at 0)
print(fruits[0])      # Output: apple
print(fruits[1])      # Output: banana
print(fruits[-1])     # Output: orange (last item)

# Modify items
fruits[1] = "grape"
print(fruits)         # Output: ['apple', 'grape', 'orange']

# List operations
fruits.append("mango")         # Add to end
fruits.insert(0, "strawberry") # Insert at position
fruits.remove("apple")         # Remove specific item
last = fruits.pop()            # Remove and return last item

print(len(fruits))             # Length of list
```

**Loop through lists:**
```python
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)

# Output:
# apple
# banana
# orange
```

---

### 9. Functions (Reusable Code)

Create your own commands:

```python
# Define a function
def greet():
    print("Hello!")
    print("Welcome to Python!")

# Call the function
greet()
```

**Functions with parameters:**
```python
def greet(name):
    print("Hello, " + name + "!")

greet("Alice")    # Output: Hello, Alice!
greet("Bob")      # Output: Hello, Bob!
```

**Functions that return values:**
```python
def add(a, b):
    result = a + b
    return result

sum = add(5, 3)
print(sum)        # Output: 8

# Or use directly
print(add(10, 20))  # Output: 30
```

**Practical examples:**
```python
def calculate_area(width, height):
    area = width * height
    return area

def is_even(number):
    return number % 2 == 0

# Using the functions
rectangle_area = calculate_area(5, 3)
print("Area:", rectangle_area)

if is_even(10):
    print("10 is even")
```

---

## Putting It All Together - A Complete Program

Let's create a simple number guessing game:

```python
import random

# Generate random number between 1 and 10
secret_number = random.randint(1, 10)

attempts = 0
max_attempts = 3

print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 10")
print(f"You have {max_attempts} attempts")

while attempts < max_attempts:
    guess = int(input("Enter your guess: "))
    attempts += 1

    if guess == secret_number:
        print(f"Congratulations! You guessed it in {attempts} attempts!")
        break
    elif guess < secret_number:
        print("Too low!")
    else:
        print("Too high!")

    remaining = max_attempts - attempts
    if remaining > 0:
        print(f"You have {remaining} attempts left")
else:
    print(f"Game over! The number was {secret_number}")
```

---

## Common Python Errors and How to Fix Them

### SyntaxError
```python
# Wrong:
print("Hello"

# Error: SyntaxError: unexpected EOF while parsing
# Fix: Close the parenthesis
print("Hello")
```

### IndentationError
```python
# Wrong:
if age > 18:
print("Adult")

# Error: IndentationError
# Fix: Indent the code inside if
if age > 18:
    print("Adult")
```

### NameError
```python
# Wrong:
print(name)

# Error: NameError: name 'name' is not defined
# Fix: Define the variable first
name = "Alice"
print(name)
```

### TypeError
```python
# Wrong:
age = "25"
print(age + 1)

# Error: TypeError: can only concatenate str to str
# Fix: Convert to integer
age = int("25")
print(age + 1)
```

---

## Best Practices

1. **Use meaningful variable names**
   ```python
   # Bad
   x = 3600

   # Good
   seconds_in_hour = 3600
   ```

2. **Add comments to explain complex code**
   ```python
   # Calculate discount price (20% off)
   discount_price = original_price * 0.8
   ```

3. **Use consistent indentation (4 spaces)**
   ```python
   if condition:
       do_something()
       do_another_thing()
   ```

4. **One task per line**
   ```python
   # Bad
   x = 5; y = 10; print(x + y)

   # Good
   x = 5
   y = 10
   print(x + y)
   ```

5. **Test your code frequently**
   - Run your code after adding each feature
   - Don't write too much before testing

---

## Practice Exercises

### Exercise 1: Personal Info
Write a program that asks for name, age, and favorite color, then prints them back.

### Exercise 2: Calculator
Create a simple calculator that adds two numbers entered by the user.

### Exercise 3: Even or Odd
Write a program that checks if a number is even or odd.

### Exercise 4: Countdown
Create a countdown from 10 to 1, then print "Blast off!"

### Exercise 5: Shopping List
Create a list of 5 items, then print each item with "I need to buy: [item]"

---

## Useful Built-in Functions

```python
# Type conversion
int()       # Convert to integer
float()     # Convert to decimal
str()       # Convert to string

# Math
abs(-5)     # Absolute value: 5
max(3, 7)   # Maximum: 7
min(3, 7)   # Minimum: 3
round(3.7)  # Round: 4

# String/List
len()       # Length
type()      # Get type of variable
print()     # Display output
input()     # Get user input
```

---

## Importing Modules

Python has many built-in modules (libraries):

```python
# Random numbers
import random
num = random.randint(1, 10)        # Random integer
choice = random.choice(['a', 'b', 'c'])

# Math operations
import math
print(math.pi)                     # 3.14159...
print(math.sqrt(16))               # 4.0

# Date and time
import datetime
now = datetime.datetime.now()
print(now)
```

---

## What's Next?

Now that you know Python basics, you can:

1. **Install VS Code** - A professional code editor
2. **Learn Jupyter Notebooks** - Interactive Python environment
3. **Explore Python libraries** - Do more with less code
4. **Build projects** - Apply what you've learned
5. **Learn Git** - Version control for your code

---

## Quick Reference Cheat Sheet

```python
# Output
print("text")

# Variables
variable_name = value

# Input
name = input("prompt: ")

# If statements
if condition:
    # code
elif other_condition:
    # code
else:
    # code

# For loop
for i in range(10):
    # code

# While loop
while condition:
    # code

# Function
def function_name(parameter):
    # code
    return value

# List
my_list = [1, 2, 3]
my_list.append(4)
```

---

## Key Takeaways

- Python is easy to learn and powerful
- Start with simple programs and build up
- Practice is the key to learning
- Don't be afraid of errors - they help you learn
- Use print() to debug and understand your code
- Comment your code to remember what it does

**Remember:** Every expert programmer was once a beginner. Keep practicing!

# Exercises and Practice - Hands-On Learning

## How to Use This Guide

These exercises are designed to reinforce what you've learned. They progress from basic to more advanced.

**Tips:**
- Try solving exercises on your own first
- If stuck, refer back to the guides
- Solutions are provided, but try not to peek!
- Practice makes perfect - repeat exercises if needed
- Experiment and modify the exercises

---

## Level 1: Terminal Basics

### Exercise 1.1: Navigate Your File System

**Task:** Using only terminal commands:
1. Find out where you currently are
2. List all files and folders
3. Go to your Desktop
4. Create a folder called `python_practice`
5. Go into that folder
6. Create three subfolders: `week1`, `week2`, `week3`
7. List the contents to verify

<details>
<summary>Solution</summary>

```bash
# 1. Where am I?
pwd

# 2. List files and folders
ls

# 3. Go to Desktop
cd Desktop

# 4. Create folder
mkdir python_practice

# 5. Enter folder
cd python_practice

# 6. Create subfolders
mkdir week1 week2 week3

# 7. Verify
ls
```
</details>

---

### Exercise 1.2: File Operations

**Task:**
1. Create a file called `notes.txt`
2. Create another file called `todo.txt`
3. Copy `notes.txt` to `notes_backup.txt`
4. Rename `todo.txt` to `tasks.txt`
5. Delete `notes_backup.txt`
6. List files to verify

<details>
<summary>Solution</summary>

**macOS/Linux:**
```bash
# 1. Create files
touch notes.txt
touch todo.txt

# 2. Copy file
cp notes.txt notes_backup.txt

# 3. Rename file
mv todo.txt tasks.txt

# 4. Delete file
rm notes_backup.txt

# 5. Verify
ls
```

**Windows PowerShell:**
```bash
# 1. Create files
New-Item notes.txt
New-Item todo.txt

# 2. Copy file
Copy-Item notes.txt notes_backup.txt

# 3. Rename file
Rename-Item todo.txt tasks.txt

# 4. Delete file
Remove-Item notes_backup.txt

# 5. Verify
ls
```
</details>

---

## Level 2: Python Basics

### Exercise 2.1: Hello Python

**Task:** Create a Python script that:
1. Prints "Welcome to Python!"
2. Prints your name
3. Prints your age
4. Prints what you want to learn

<details>
<summary>Solution</summary>

Create `hello.py`:
```python
print("Welcome to Python!")
print("My name is Alice")
print("I am 25 years old")
print("I want to learn data science")
```

Run it:
```bash
python3 hello.py
```
</details>

---

### Exercise 2.2: Variables and Math

**Task:** Create a program that:
1. Stores your name in a variable
2. Stores your birth year in a variable
3. Calculates your age (assume current year is 2024)
4. Prints: "Hello [name], you are approximately [age] years old"

<details>
<summary>Solution</summary>

Create `age_calculator.py`:
```python
# Variables
name = "Alice"
birth_year = 1998
current_year = 2024

# Calculate age
age = current_year - birth_year

# Output
print(f"Hello {name}, you are approximately {age} years old")
```
</details>

---

### Exercise 2.3: User Input

**Task:** Create a program that:
1. Asks the user for their name
2. Asks for their favorite color
3. Asks for their favorite number
4. Prints a personalized message using all three inputs

<details>
<summary>Solution</summary>

Create `user_info.py`:
```python
# Get input from user
name = input("What is your name? ")
color = input("What is your favorite color? ")
number = input("What is your favorite number? ")

# Print personalized message
print(f"Hello {name}!")
print(f"I see that {color} is your favorite color.")
print(f"And {number} is your lucky number!")
```
</details>

---

### Exercise 2.4: Simple Calculator

**Task:** Create a calculator that:
1. Asks the user for two numbers
2. Adds them together
3. Displays the result

**Bonus:** Also show subtraction, multiplication, and division

<details>
<summary>Solution</summary>

Create `calculator.py`:
```python
# Get numbers from user
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Calculate
addition = num1 + num2
subtraction = num1 - num2
multiplication = num1 * num2
division = num1 / num2

# Display results
print(f"\n{num1} + {num2} = {addition}")
print(f"{num1} - {num2} = {subtraction}")
print(f"{num1} × {num2} = {multiplication}")
print(f"{num1} ÷ {num2} = {division}")
```
</details>

---

### Exercise 2.5: Decision Making

**Task:** Create a program that:
1. Asks the user for their age
2. If age is 18 or above, print "You can vote!"
3. If age is 16 or 17, print "You can vote in 2 years" (or 1 year)
4. Otherwise, print "You're too young to vote yet"

<details>
<summary>Solution</summary>

Create `voting_check.py`:
```python
age = int(input("How old are you? "))

if age >= 18:
    print("You can vote!")
elif age == 17:
    print("You can vote in 1 year")
elif age == 16:
    print("You can vote in 2 years")
else:
    years_to_wait = 18 - age
    print(f"You can vote in {years_to_wait} years")
```
</details>

---

### Exercise 2.6: Loops - Countdown

**Task:** Create a program that:
1. Counts down from 10 to 1
2. After reaching 1, prints "Happy New Year!"

<details>
<summary>Solution</summary>

Create `countdown.py`:
```python
# Countdown from 10 to 1
for i in range(10, 0, -1):
    print(i)

print("Happy New Year!")
```
</details>

---

### Exercise 2.7: Loops - Multiplication Table

**Task:** Create a program that:
1. Asks the user for a number
2. Displays the multiplication table for that number (1-10)

Example output for 5:
```
5 × 1 = 5
5 × 2 = 10
...
5 × 10 = 50
```

<details>
<summary>Solution</summary>

Create `multiplication_table.py`:
```python
number = int(input("Enter a number: "))

print(f"\nMultiplication table for {number}:")
for i in range(1, 11):
    result = number * i
    print(f"{number} × {i} = {result}")
```
</details>

---

### Exercise 2.8: Working with Lists

**Task:** Create a program that:
1. Creates a list of your 5 favorite fruits
2. Prints each fruit on a new line
3. Adds a new fruit to the list
4. Removes one fruit from the list
5. Prints the final list

<details>
<summary>Solution</summary>

Create `fruit_list.py`:
```python
# Create list
fruits = ["apple", "banana", "orange", "mango", "grape"]

# Print each fruit
print("My favorite fruits:")
for fruit in fruits:
    print(f"- {fruit}")

# Add a fruit
fruits.append("strawberry")
print("\nAdded strawberry!")

# Remove a fruit
fruits.remove("banana")
print("Removed banana!")

# Final list
print("\nFinal list of fruits:")
for fruit in fruits:
    print(f"- {fruit}")
```
</details>

---

### Exercise 2.9: Functions

**Task:** Create a program with these functions:
1. `greet(name)` - returns a greeting message
2. `square(number)` - returns the square of a number
3. `is_even(number)` - returns True if even, False if odd

Then call each function with different values.

<details>
<summary>Solution</summary>

Create `my_functions.py`:
```python
def greet(name):
    return f"Hello, {name}! Welcome!"

def square(number):
    return number ** 2

def is_even(number):
    return number % 2 == 0

# Test the functions
print(greet("Alice"))
print(greet("Bob"))

print(f"Square of 5 is {square(5)}")
print(f"Square of 12 is {square(12)}")

print(f"Is 10 even? {is_even(10)}")
print(f"Is 7 even? {is_even(7)}")
```
</details>

---

### Exercise 2.10: Number Guessing Game

**Task:** Create a game where:
1. Computer picks a random number between 1 and 10
2. User gets 3 attempts to guess
3. After each guess, tell them if they're too high or too low
4. If they guess correctly, congratulate them
5. If they run out of attempts, reveal the number

<details>
<summary>Solution</summary>

Create `guessing_game.py`:
```python
import random

# Computer picks a number
secret_number = random.randint(1, 10)
attempts = 3

print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 10")
print(f"You have {attempts} attempts\n")

# Game loop
for attempt in range(1, attempts + 1):
    guess = int(input(f"Attempt {attempt}: Enter your guess: "))

    if guess == secret_number:
        print(f"\nCongratulations! You guessed it in {attempt} attempts!")
        break
    elif guess < secret_number:
        print("Too low!")
    else:
        print("Too high!")

    # Show remaining attempts
    remaining = attempts - attempt
    if remaining > 0:
        print(f"You have {remaining} attempts left\n")
else:
    print(f"\nGame Over! The number was {secret_number}")
```
</details>

---

## Level 3: VS Code & Project Setup

### Exercise 3.1: Set Up a Project in VS Code

**Task:**
1. Create a folder called `my_python_project`
2. Open it in VS Code
3. Create a file structure:
   ```
   my_python_project/
   ├── main.py
   ├── utils.py
   └── README.md
   ```
4. In `utils.py`, create two functions: `add(a, b)` and `multiply(a, b)`
5. In `main.py`, import and use these functions
6. Run the program from VS Code terminal

<details>
<summary>Solution</summary>

**Terminal commands:**
```bash
mkdir my_python_project
cd my_python_project
code .
```

**utils.py:**
```python
def add(a, b):
    """Add two numbers"""
    return a + b

def multiply(a, b):
    """Multiply two numbers"""
    return a * b
```

**main.py:**
```python
from utils import add, multiply

# Test the functions
result1 = add(5, 3)
result2 = multiply(4, 7)

print(f"5 + 3 = {result1}")
print(f"4 × 7 = {result2}")
```

**Run:**
```bash
python main.py
```
</details>

---

### Exercise 3.2: Create a To-Do List Program

**Task:** Create a simple command-line to-do list with these features:
1. Display current to-do items
2. Add a new item
3. Mark an item as complete (remove it)
4. Use functions to organize code
5. Use a loop to keep program running until user quits

<details>
<summary>Solution</summary>

Create `todo.py`:
```python
def display_todos(todos):
    """Display all to-do items"""
    if not todos:
        print("\nNo tasks yet!")
    else:
        print("\nYour To-Do List:")
        for i, task in enumerate(todos, 1):
            print(f"{i}. {task}")

def add_todo(todos):
    """Add a new to-do item"""
    task = input("Enter task: ")
    todos.append(task)
    print(f"Added: {task}")

def complete_todo(todos):
    """Mark a task as complete"""
    display_todos(todos)
    if todos:
        index = int(input("Enter task number to complete: ")) - 1
        if 0 <= index < len(todos):
            completed = todos.pop(index)
            print(f"Completed: {completed}")
        else:
            print("Invalid task number!")

def main():
    """Main program loop"""
    todos = []

    while True:
        print("\n--- TO-DO LIST ---")
        print("1. View tasks")
        print("2. Add task")
        print("3. Complete task")
        print("4. Quit")

        choice = input("\nChoose an option: ")

        if choice == "1":
            display_todos(todos)
        elif choice == "2":
            add_todo(todos)
        elif choice == "3":
            complete_todo(todos)
        elif choice == "4":
            print("Goodbye!")
            break
        else:
            print("Invalid choice!")

if __name__ == "__main__":
    main()
```
</details>

---

## Level 4: Git & GitHub

### Exercise 4.1: Create Your First Repository

**Task:**
1. Create a new folder called `git_practice`
2. Initialize it as a Git repository
3. Create a `README.md` file with project description
4. Create a Python file with a simple program
5. Make your first commit
6. Check the git log

<details>
<summary>Solution</summary>

```bash
# Create and navigate to folder
mkdir git_practice
cd git_practice

# Initialize Git
git init

# Create README
echo "# Git Practice Project" > README.md
echo "This is my first Git repository!" >> README.md

# Create Python file
echo "print('Hello from Git!')" > hello.py

# Check status
git status

# Stage files
git add README.md hello.py

# Commit
git commit -m "Initial commit: Add README and hello script"

# View history
git log
```
</details>

---

### Exercise 4.2: Push to GitHub

**Task:**
1. Create a new repository on GitHub called `python-exercises`
2. Connect your local `git_practice` folder to GitHub
3. Push your code to GitHub
4. Verify it appears on GitHub

<details>
<summary>Solution</summary>

```bash
# Add remote (replace with your username)
git remote add origin https://github.com/your-username/python-exercises.git

# Push to GitHub
git push -u origin main

# Check it worked
git remote -v
```

Then visit `https://github.com/your-username/python-exercises` in your browser.
</details>

---

### Exercise 4.3: Make Changes and Update

**Task:**
1. Add a new function to your Python file
2. Check what changed with git diff
3. Stage and commit the changes
4. Push to GitHub

<details>
<summary>Solution</summary>

**Edit hello.py:**
```python
print('Hello from Git!')

def greet(name):
    return f"Hello, {name}!"

print(greet("World"))
```

**Git commands:**
```bash
# See what changed
git diff

# Stage changes
git add hello.py

# Commit
git commit -m "Add greet function"

# Push
git push
```
</details>

---

### Exercise 4.4: Work with Branches

**Task:**
1. Create a new branch called `feature-calculator`
2. Add a calculator.py file with basic operations
3. Commit your changes
4. Switch back to main branch
5. Merge the feature branch
6. Delete the feature branch

<details>
<summary>Solution</summary>

```bash
# Create and switch to new branch
git checkout -b feature-calculator

# Create calculator file
cat > calculator.py << EOF
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

print(f"5 + 3 = {add(5, 3)}")
print(f"10 - 4 = {subtract(10, 4)}")
EOF

# Commit
git add calculator.py
git commit -m "Add calculator with add and subtract functions"

# Switch to main
git checkout main

# Merge feature
git merge feature-calculator

# Delete feature branch
git branch -d feature-calculator

# Push to GitHub
git push
```
</details>

---

## Level 5: Jupyter Notebook

### Exercise 5.1: Create Your First Notebook

**Task:**
1. Start Jupyter Notebook
2. Create a new notebook called "Python Basics Practice"
3. Add a Markdown cell with a title and description
4. Add Code cells with:
   - Variable assignments
   - Mathematical operations
   - A simple function
5. Run all cells and save the notebook

<details>
<summary>Solution</summary>

**Start Jupyter:**
```bash
jupyter notebook
```

**Cell 1 (Markdown):**
```markdown
# Python Basics Practice

This notebook demonstrates Python fundamentals.
```

**Cell 2 (Code):**
```python
# Variables
name = "Alice"
age = 25
print(f"{name} is {age} years old")
```

**Cell 3 (Code):**
```python
# Math operations
x = 10
y = 3
print(f"Sum: {x + y}")
print(f"Product: {x * y}")
```

**Cell 4 (Code):**
```python
# Function
def celsius_to_fahrenheit(celsius):
    return (celsius * 9/5) + 32

temp_c = 25
temp_f = celsius_to_fahrenheit(temp_c)
print(f"{temp_c}°C = {temp_f}°F")
```

Run each cell with `Shift+Enter`, then save with `Ctrl+S`.
</details>

---

### Exercise 5.2: Data Analysis in Jupyter

**Task:** Create a notebook that:
1. Creates a list of numbers (grades)
2. Calculates average, highest, and lowest grade
3. Displays results
4. Uses markdown to explain each step

<details>
<summary>Solution</summary>

**Cell 1 (Markdown):**
```markdown
# Grade Analysis

Analyzing student grades to find average, highest, and lowest scores.
```

**Cell 2 (Markdown):**
```markdown
## Data Preparation

First, let's create a list of student grades.
```

**Cell 3 (Code):**
```python
# Student grades
grades = [85, 92, 78, 95, 88, 76, 90, 84, 91, 87]
print(f"Total students: {len(grades)}")
print(f"Grades: {grades}")
```

**Cell 4 (Markdown):**
```markdown
## Analysis

Calculate statistics for the grades.
```

**Cell 5 (Code):**
```python
# Calculate statistics
average = sum(grades) / len(grades)
highest = max(grades)
lowest = min(grades)

print(f"Average grade: {average:.2f}")
print(f"Highest grade: {highest}")
print(f"Lowest grade: {lowest}")
```

**Cell 6 (Markdown):**
```markdown
## Conclusion

The class performed well with an average of **{average:.2f}**.
```
</details>

---

## Integrated Project: Personal Portfolio

### Final Project

**Task:** Create a complete project that uses everything you've learned:

1. **Setup:**
   - Create a new folder `personal_portfolio`
   - Initialize Git
   - Create a virtual environment (bonus)
   - Open in VS Code

2. **Create Files:**
   - `main.py` - Main program
   - `bio.py` - Personal information module
   - `skills.py` - Skills and experience module
   - `README.md` - Project documentation
   - `.gitignore` - Ignore unnecessary files

3. **Code Requirements:**
   - Use functions
   - Use lists or dictionaries
   - Get user input
   - Display formatted output

4. **Git Requirements:**
   - Multiple commits with good messages
   - At least one feature branch
   - Push to GitHub

5. **Jupyter (Optional):**
   - Create a notebook version of your portfolio

<details>
<summary>Example Solution</summary>

**bio.py:**
```python
def get_bio():
    """Return personal bio information"""
    return {
        "name": "Alice Johnson",
        "age": 25,
        "location": "New York",
        "email": "alice@example.com"
    }

def display_bio():
    """Display bio in formatted way"""
    bio = get_bio()
    print("\n=== PERSONAL INFORMATION ===")
    print(f"Name: {bio['name']}")
    print(f"Age: {bio['age']}")
    print(f"Location: {bio['location']}")
    print(f"Email: {bio['email']}")
```

**skills.py:**
```python
def get_skills():
    """Return list of skills"""
    return [
        "Python Programming",
        "Git & GitHub",
        "VS Code",
        "Jupyter Notebooks",
        "Problem Solving"
    ]

def display_skills():
    """Display skills list"""
    skills = get_skills()
    print("\n=== SKILLS ===")
    for i, skill in enumerate(skills, 1):
        print(f"{i}. {skill}")
```

**main.py:**
```python
from bio import display_bio
from skills import display_skills

def main():
    """Main portfolio display"""
    print("╔════════════════════════════════╗")
    print("║     PERSONAL PORTFOLIO         ║")
    print("╚════════════════════════════════╝")

    display_bio()
    display_skills()

    print("\n=== ABOUT ME ===")
    print("I'm a beginner Python programmer passionate about")
    print("learning new technologies and building cool projects!")

    print("\n" + "="*40)
    print("Thank you for viewing my portfolio!")
    print("="*40)

if __name__ == "__main__":
    main()
```

**README.md:**
```markdown
# Personal Portfolio

A command-line portfolio showcasing my information and skills.

## How to Run

```bash
python main.py
```

## Features

- Display personal information
- List skills and technologies
- Modular code structure

## Technologies Used

- Python 3
- Git & GitHub

## Author

Alice Johnson
```

**.gitignore:**
```
__pycache__/
*.pyc
.venv/
.DS_Store
```

**Git workflow:**
```bash
git init
git add .
git commit -m "Initial commit: Add portfolio structure"

git checkout -b feature-skills
# Add skills.py
git add skills.py
git commit -m "Add skills module"

git checkout main
git merge feature-skills

# Continue with more features...
```
</details>

---

## Practice Tips

1. **Code Every Day:** Even 30 minutes helps
2. **Type Code Yourself:** Don't copy-paste
3. **Experiment:** Modify exercises to learn more
4. **Debug:** When errors occur, figure out why
5. **Build Projects:** Apply what you learn to real projects
6. **Ask Questions:** Use Stack Overflow, forums, communities
7. **Review:** Go back to earlier exercises periodically

---

## Next Steps

After completing these exercises:

1. **Build Personal Projects:**
   - Todo list app
   - Expense tracker
   - Simple game
   - Web scraper

2. **Learn More Python:**
   - Object-Oriented Programming (OOP)
   - File handling
   - APIs and web requests
   - Data analysis with pandas

3. **Contribute to Open Source:**
   - Find beginner-friendly projects on GitHub
   - Fix documentation
   - Add small features

4. **Join Communities:**
   - Python Discord servers
   - Reddit (r/learnpython)
   - Stack Overflow
   - Local coding meetups

---

## Keep Learning

Practice is the key to mastery. These exercises are just the beginning. Keep coding, keep learning, and most importantly - have fun!

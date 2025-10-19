# Jupyter Notebook Guide - Interactive Python Environment

## What is Jupyter Notebook?

Jupyter Notebook is an open-source web application that allows you to create and share documents containing:
- **Live code** that you can run
- **Visualizations** (charts, graphs, images)
- **Explanatory text** (using Markdown)
- **Equations** (using LaTeX)

Think of it as an interactive document where you can write code, see results immediately, and add explanations alongside.

---

## Why Use Jupyter Notebooks?

- **Interactive:** Run code cell by cell and see results instantly
- **Visual:** Display graphs, charts, images inline
- **Documented:** Mix code with explanations
- **Exploratory:** Perfect for data analysis and experimentation
- **Shareable:** Easy to share with others (.ipynb files)

**Popular Use Cases:**
- Data analysis and visualization
- Machine learning experiments
- Teaching and learning Python
- Scientific computing
- Prototyping and experimentation

---

## Installing Jupyter Notebook

### Method 1: Using pip (Recommended)

**Step 1: Open Terminal**

**Step 2: Install Jupyter**

```bash
# Make sure pip is up to date
python3 -m pip install --upgrade pip

# Install Jupyter
python3 -m pip install jupyter

# Or on Windows:
python -m pip install --upgrade pip
python -m pip install jupyter
```

**Step 3: Verify Installation**

```bash
jupyter --version
```

You should see version information for Jupyter components.

---

### Method 2: Using Anaconda

Anaconda is a Python distribution that includes Jupyter and many scientific libraries.

**Step 1: Download Anaconda**
- Go to [anaconda.com/download](https://www.anaconda.com/download)
- Download for your operating system
- Choose Python 3.x version

**Step 2: Install**
- Run the installer
- Follow the installation wizard
- Jupyter Notebook comes pre-installed!

**Step 3: Launch**
- Open "Anaconda Navigator"
- Click "Launch" under Jupyter Notebook

---

## Starting Jupyter Notebook

### From Terminal

**Step 1: Navigate to Your Project Folder**

```bash
cd Desktop/my_project
```

**Step 2: Start Jupyter**

```bash
jupyter notebook
```

**What happens:**
- A browser window opens automatically
- You see the Jupyter Dashboard
- URL is usually: `http://localhost:8888`
- Terminal shows server logs (keep this window open!)

**To Stop Jupyter:**
- Go to terminal where Jupyter is running
- Press `Ctrl+C` twice
- Or close the terminal window

---

### From Anaconda Navigator

1. Open Anaconda Navigator
2. Click "Launch" under Jupyter Notebook
3. Browser opens with Jupyter Dashboard

---

## Jupyter Dashboard

When you start Jupyter, you see the Dashboard:

```
┌─────────────────────────────────────────────┐
│ Jupyter                             Logout  │
├─────────────────────────────────────────────┤
│ Files  Running  Clusters                    │
├─────────────────────────────────────────────┤
│ Upload  New ▼                               │
├─────────────────────────────────────────────┤
│ 📁 Desktop                                  │
│ 📁 Documents                                │
│ 📄 my_notebook.ipynb                        │
│ 🐍 my_script.py                             │
└─────────────────────────────────────────────┘
```

**Features:**
- **Files Tab:** Browse your files and folders
- **Running Tab:** See active notebooks
- **New Button:** Create new notebook or file
- **Upload Button:** Upload files to current directory

---

## Creating Your First Notebook

### Step 1: Create a New Notebook

1. In Jupyter Dashboard, click "New" (top right)
2. Select "Python 3" under Notebooks
3. A new browser tab opens with an empty notebook

### Step 2: Rename Your Notebook

1. Click on "Untitled" at the top
2. Type a new name (e.g., "My First Notebook")
3. Click "Rename"

**Note:** Notebooks are saved with `.ipynb` extension

---

## Understanding the Notebook Interface

```
┌──────────────────────────────────────────────────┐
│ Jupyter  My First Notebook      Last saved: ... │
├──────────────────────────────────────────────────┤
│ File Edit View Insert Cell Kernel Widgets Help  │
├──────────────────────────────────────────────────┤
│ ⏸ ⏹ ↻ ▶▶ | + ✂ 📋 ⬆ ⬇ | Code ▼ | ⌨ | ... │
├──────────────────────────────────────────────────┤
│ In [1]: _                                        │
│ │       print("Hello, Jupyter!")                 │
│ │                                                │
│ Out[1]: Hello, Jupyter!                          │
├──────────────────────────────────────────────────┤
│ In [2]: _                                        │
│ │                                                │
└──────────────────────────────────────────────────┘
```

**Components:**
- **Menu Bar:** File operations, editing, running code
- **Toolbar:** Quick actions (save, add cell, run, etc.)
- **Cells:** Where you write code or text
- **In [n]:** Input cell (code to run)
- **Out[n]:** Output (results of code)

---

## Working with Cells

Notebooks are made up of cells. There are two main types:

### 1. Code Cells

Contain Python code that can be executed.

**Example:**
```python
# This is a code cell
print("Hello, World!")
x = 5 + 3
print(x)
```

### 2. Markdown Cells

Contain formatted text, headings, lists, links, images.

**Example:**
```markdown
# This is a Heading
This is **bold** and this is *italic*
- List item 1
- List item 2
```

---

## Cell Operations

### Creating Cells

**Using Toolbar:**
- Click the `+` button to add a cell below current cell

**Using Keyboard:**
- Press `B` to add cell below (in command mode)
- Press `A` to add cell above (in command mode)

### Deleting Cells

**Method 1:**
- Click on cell to select it
- Press `D` twice (DD) in command mode

**Method 2:**
- Edit → Delete Cells

### Moving Cells

**Using Toolbar:**
- Click ⬆ or ⬇ arrows to move cell up or down

**Using Keyboard:**
- Select cell and use drag handle on left

### Changing Cell Type

**Method 1:**
- Click dropdown in toolbar (shows "Code" or "Markdown")
- Select desired type

**Method 2 (Keyboard):**
- Press `M` to change to Markdown (in command mode)
- Press `Y` to change to Code (in command mode)

---

## Running Code

### Run a Single Cell

**Method 1: Toolbar**
- Click the "Run" button (▶️)

**Method 2: Keyboard (Recommended)**
- `Shift + Enter`: Run cell and move to next cell
- `Ctrl + Enter`: Run cell and stay on same cell
- `Alt + Enter`: Run cell and insert new cell below

### Run Multiple Cells

**Menu:**
- Cell → Run All
- Cell → Run All Above
- Cell → Run All Below

---

## Keyboard Shortcuts

Jupyter has two modes:

### 1. Command Mode (Blue Border)

Navigate and manipulate cells. Press `Esc` to enter command mode.

| Shortcut | Action |
|----------|--------|
| `Enter` | Enter edit mode |
| `A` | Insert cell above |
| `B` | Insert cell below |
| `DD` | Delete cell |
| `M` | Change to Markdown |
| `Y` | Change to Code |
| `C` | Copy cell |
| `X` | Cut cell |
| `V` | Paste cell |
| `Z` | Undo cell deletion |
| `Shift+Up/Down` | Select multiple cells |
| `Shift+M` | Merge selected cells |

### 2. Edit Mode (Green Border)

Edit the content of a cell. Press `Enter` to enter edit mode.

| Shortcut | Action |
|----------|--------|
| `Esc` | Enter command mode |
| `Ctrl+/` or `Cmd+/` | Comment/uncomment |
| `Tab` | Code completion or indent |
| `Shift+Tab` | Tooltip (function help) |
| `Ctrl+]` | Indent |
| `Ctrl+[` | Dedent |

### Running Cells

| Shortcut | Action |
|----------|--------|
| `Shift+Enter` | Run cell, select below |
| `Ctrl+Enter` | Run cell |
| `Alt+Enter` | Run cell, insert below |

**Pro Tip:** Press `H` in command mode to see all shortcuts!

---

## Your First Notebook Example

Let's create a simple data analysis notebook:

### Cell 1 (Markdown):
```markdown
# My First Data Analysis

This notebook demonstrates basic Python operations.
```

### Cell 2 (Code):
```python
# Import libraries
import math

print("Python is running in Jupyter!")
```

### Cell 3 (Markdown):
```markdown
## Basic Calculations

Let's perform some mathematical operations.
```

### Cell 4 (Code):
```python
# Variables
price = 100
quantity = 5

# Calculate total
total = price * quantity
print(f"Total cost: ${total}")

# Calculate with discount
discount = 0.1
final_price = total * (1 - discount)
print(f"Price after 10% discount: ${final_price}")
```

### Cell 5 (Markdown):
```markdown
## Working with Lists
```

### Cell 6 (Code):
```python
# Create a list of numbers
numbers = [10, 20, 30, 40, 50]

# Calculate sum
total = sum(numbers)
print(f"Sum: {total}")

# Calculate average
average = total / len(numbers)
print(f"Average: {average}")

# Find max and min
print(f"Maximum: {max(numbers)}")
print(f"Minimum: {min(numbers)}")
```

---

## Markdown Basics for Jupyter

### Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
```

### Text Formatting

```markdown
**Bold text**
*Italic text*
***Bold and Italic***
~~Strikethrough~~
`code`
```

### Lists

```markdown
Unordered list:
- Item 1
- Item 2
  - Sub-item 2.1
  - Sub-item 2.2

Ordered list:
1. First item
2. Second item
3. Third item
```

### Links and Images

```markdown
[Link text](https://example.com)
![Image alt text](image-url.jpg)
```

### Code Blocks

````markdown
```python
def hello():
    print("Hello, World!")
```
````

### Tables

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Row 1    | Data     | Data     |
| Row 2    | Data     | Data     |
```

---

## Magic Commands

Jupyter has special commands called "magics" that start with `%` (line magic) or `%%` (cell magic).

### Useful Magic Commands

**Timing code:**
```python
# Time a single line
%timeit sum(range(100))

# Time entire cell
%%timeit
total = 0
for i in range(100):
    total += i
```

**Running external Python files:**
```python
%run my_script.py
```

**Display all variables:**
```python
%whos
```

**Clear output:**
```python
%clear
```

**Get current working directory:**
```python
%pwd
```

**List files:**
```python
%ls
```

**Execute shell commands:**
```python
!pip install numpy
!ls -la
!python --version
```

---

## Working with Data and Visualizations

### Installing Data Libraries

```bash
# In terminal or in a notebook cell with !
pip install pandas matplotlib numpy
```

### Example: Simple Data Visualization

```python
# Import libraries
import matplotlib.pyplot as plt
import numpy as np

# Create data
x = np.linspace(0, 10, 100)
y = np.sin(x)

# Create plot
plt.figure(figsize=(10, 6))
plt.plot(x, y, label='sin(x)')
plt.xlabel('x')
plt.ylabel('y')
plt.title('Sine Wave')
plt.legend()
plt.grid(True)
plt.show()
```

### Example: Working with DataFrames

```python
import pandas as pd

# Create a simple dataset
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 30, 35, 28],
    'City': ['New York', 'Paris', 'London', 'Tokyo']
}

# Create DataFrame
df = pd.DataFrame(data)

# Display
display(df)  # Better than print() in Jupyter

# Basic statistics
print(df.describe())
```

---

## Saving and Exporting

### Auto-save

Jupyter auto-saves your notebook every few minutes.

**Manual Save:**
- Click the save icon (💾)
- Press `Ctrl+S` or `Cmd+S`
- File → Save and Checkpoint

### Export Notebook

**File → Download as:**

1. **Notebook (.ipynb)** - Original format
2. **Python (.py)** - Extract code only
3. **HTML (.html)** - Static webpage
4. **Markdown (.md)** - Text format
5. **PDF** - Requires LaTeX installation

**Using Command Line:**
```bash
# Convert to HTML
jupyter nbconvert --to html my_notebook.ipynb

# Convert to Python script
jupyter nbconvert --to python my_notebook.ipynb

# Convert to PDF
jupyter nbconvert --to pdf my_notebook.ipynb
```

---

## Jupyter in VS Code

VS Code has excellent Jupyter support!

### Setup

1. Install Python extension in VS Code
2. Open or create a `.ipynb` file
3. VS Code opens Jupyter interface

### Features

- Native Jupyter experience in VS Code
- IntelliSense and code completion
- Variable explorer
- Debugging support
- No need to run `jupyter notebook` in terminal

### Creating Notebook in VS Code

1. Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Type "Jupyter: Create New Jupyter Notebook"
3. Or create a file with `.ipynb` extension

---

## Best Practices

### 1. Organize Your Notebook

```markdown
# Title

## Introduction
Brief description of what the notebook does

## Setup
Import libraries and load data

## Analysis
Main code and analysis

## Results
Display results and visualizations

## Conclusion
Summary of findings
```

### 2. Use Markdown Liberally

Explain what your code does:
```markdown
## Data Cleaning

We need to remove missing values and outliers.
```

### 3. Keep Cells Small and Focused

- One task per cell
- Easier to debug
- Better readability

### 4. Clear Outputs Before Sharing

Kernel → Restart & Clear Output

### 5. Use Meaningful Variable Names

```python
# Bad
df1 = pd.read_csv('data.csv')

# Good
sales_data = pd.read_csv('sales_report.csv')
```

### 6. Add Cell Labels

Use markdown headers to create sections.

---

## Common Issues and Solutions

### Kernel Not Starting

**Solution:**
1. Kernel → Restart
2. Close and reopen notebook
3. Restart Jupyter server

### Cell Stuck Running

**Solution:**
1. Kernel → Interrupt
2. Or click the stop button (⏹)
3. If that fails: Kernel → Restart

### Import Errors

**Solution:**
```python
# Install package in notebook
!pip install package_name

# Then restart kernel
```

### Out of Memory

**Solution:**
1. Kernel → Restart
2. Clear output of cells
3. Delete large unused variables:
   ```python
   del large_variable
   ```

### Notebook Won't Open

**Solution:**
1. Check if Jupyter server is running
2. Try a different browser
3. Clear browser cache
4. Restart Jupyter server

---

## Keyboard Shortcuts Cheat Sheet

### Command Mode (Press Esc)

- `A` - Add cell above
- `B` - Add cell below
- `DD` - Delete cell
- `M` - Markdown cell
- `Y` - Code cell
- `C` - Copy cell
- `V` - Paste cell
- `Z` - Undo delete

### Edit Mode (Press Enter)

- `Ctrl/Cmd + /` - Comment
- `Tab` - Autocomplete
- `Shift + Tab` - Function help

### Both Modes

- `Shift + Enter` - Run and select next
- `Ctrl + Enter` - Run cell
- `Ctrl/Cmd + S` - Save
- `H` - Show shortcuts

---

## Sharing Notebooks

### GitHub

1. Push `.ipynb` file to GitHub
2. GitHub automatically renders notebooks
3. Others can view (but not run) your notebook

### nbviewer

1. Upload notebook to GitHub or Dropbox
2. Go to [nbviewer.org](https://nbviewer.org)
3. Paste URL
4. Get a shareable link

### Google Colab

1. Upload notebook to Google Drive
2. Open with Google Colaboratory
3. Share like any Google Doc
4. Others can run the notebook!

### Binder

1. Push notebook to GitHub
2. Go to [mybinder.org](https://mybinder.org)
3. Enter repository URL
4. Get a link that launches interactive notebook

---

## Next Steps

Now that you know Jupyter Notebooks:

1. **Practice:** Create notebooks for different tasks
2. **Learn pandas:** Data manipulation library
3. **Learn matplotlib/seaborn:** Data visualization
4. **Explore:** Try example notebooks from GitHub
5. **Share:** Publish your notebooks online

---

## Resources

**Official Documentation:**
- [Jupyter Documentation](https://jupyter.org/documentation)
- [Jupyter Notebook Shortcuts](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html#keyboard-shortcuts)

**Learning Resources:**
- [Jupyter Notebook Tutorial](https://www.dataquest.io/blog/jupyter-notebook-tutorial/)
- [Real Python Jupyter Guide](https://realpython.com/jupyter-notebook-introduction/)

**Example Notebooks:**
- [Gallery of Interesting Notebooks](https://github.com/jupyter/jupyter/wiki)
- [Data Science Notebooks](https://github.com/donnemartin/data-science-ipython-notebooks)

---

## Key Takeaways

- Jupyter Notebooks combine code, output, and documentation
- Perfect for data analysis, learning, and experimentation
- Use `Shift+Enter` to run cells
- Mix Code and Markdown cells for clarity
- Two modes: Command (blue) and Edit (green)
- Can export to multiple formats (HTML, PDF, Python)
- Works standalone or integrated with VS Code
- Great for sharing interactive work

**Start experimenting with Jupyter - it's one of the best tools for learning Python!**

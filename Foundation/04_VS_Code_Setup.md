# VS Code Setup Guide - Your Professional Code Editor

## What is VS Code?

Visual Studio Code (VS Code) is a free, powerful code editor developed by Microsoft. It's the most popular code editor among developers worldwide.

### Why VS Code?

- **Free and Open Source**
- **Lightweight but Powerful**
- **IntelliSense** - Smart code completion
- **Integrated Terminal** - Run commands without leaving the editor
- **Extensions** - Customize with thousands of add-ons
- **Git Integration** - Built-in version control
- **Cross-platform** - Works on Mac, Windows, and Linux

---

## Installing VS Code

### macOS

**Step 1: Download**
1. Go to [code.visualstudio.com](https://code.visualstudio.com)
2. Click "Download for Mac"
3. Download the `.zip` file

**Step 2: Install**
1. Open the downloaded `.zip` file
2. Drag "Visual Studio Code" to your Applications folder
3. Open VS Code from Applications

**Step 3: Add to PATH (Optional but Recommended)**
1. Open VS Code
2. Press `Cmd+Shift+P` to open Command Palette
3. Type "shell command"
4. Select "Shell Command: Install 'code' command in PATH"
5. Now you can open VS Code from terminal with `code .`

---

### Windows

**Step 1: Download**
1. Go to [code.visualstudio.com](https://code.visualstudio.com)
2. Click "Download for Windows"
3. Download the installer

**Step 2: Install**
1. Run the downloaded `.exe` file
2. Accept the license agreement
3. **Important:** Check these options:
   - ✅ Add "Open with Code" action to Windows Explorer context menu
   - ✅ Add "Open with Code" action to Windows Explorer directory context menu
   - ✅ Register Code as an editor for supported file types
   - ✅ Add to PATH
4. Click "Install"
5. Launch VS Code

---

### Linux (Ubuntu/Debian)

**Method 1: Using Package Manager**

```bash
# Update package list
sudo apt update

# Install dependencies
sudo apt install software-properties-common apt-transport-https wget

# Import Microsoft GPG key
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -

# Add VS Code repository
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"

# Install VS Code
sudo apt update
sudo apt install code
```

**Method 2: Download .deb Package**
1. Go to [code.visualstudio.com](https://code.visualstudio.com)
2. Click "Download for Linux (.deb)"
3. Install with: `sudo dpkg -i <downloaded-file>.deb`

**Launch VS Code:**
```bash
code
```

---

## First Time Setup

### Welcome Screen

When you first open VS Code, you'll see a Welcome tab. You can:
- Choose a color theme
- Learn keyboard shortcuts
- Install extensions
- Open a folder

### Choose a Theme

1. Press `Cmd+K Cmd+T` (Mac) or `Ctrl+K Ctrl+T` (Windows/Linux)
2. Use arrow keys to preview themes
3. Press Enter to select

**Popular themes:**
- Dark+ (default dark)
- Light+ (default light)
- Monokai
- Dracula

---

## Essential Extensions for Python

Extensions add functionality to VS Code. Here are the must-haves for Python:

### Installing Extensions

**Method 1: Extensions View**
1. Click the Extensions icon in sidebar (or press `Cmd+Shift+X` / `Ctrl+Shift+X`)
2. Search for extension name
3. Click "Install"

**Method 2: Command Palette**
1. Press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux)
2. Type "Extensions: Install Extensions"
3. Search and install

---

### 1. Python Extension (Microsoft) - ESSENTIAL

**Installation:**
1. Open Extensions view
2. Search for "Python"
3. Install the one by Microsoft (it has the most downloads)

**What it provides:**
- IntelliSense (auto-completion)
- Linting (error detection)
- Debugging
- Code formatting
- Jupyter Notebook support
- Testing support

---

### 2. Pylance - ESSENTIAL

Usually installed automatically with Python extension.

**What it provides:**
- Fast, feature-rich language support
- Type checking
- Auto-imports
- Better IntelliSense

---

### 3. Python Indent

**Search:** "Python Indent"

**What it does:**
- Automatically fixes indentation when you press Enter
- Saves time and prevents indentation errors

---

### 4. Code Runner

**Search:** "Code Runner"

**What it does:**
- Run Python files with a single click
- Shows output in the terminal

---

### 5. Prettier (Optional)

**Search:** "Prettier - Code formatter"

**What it does:**
- Automatically formats your code
- Makes code look consistent

---

### 6. Material Icon Theme (Optional)

**Search:** "Material Icon Theme"

**What it does:**
- Adds nice icons to files and folders
- Makes navigation easier

---

## Essential Settings

### Open Settings

**Method 1:**
- Mac: `Cmd + ,`
- Windows/Linux: `Ctrl + ,`

**Method 2:**
- Click gear icon (⚙️) in bottom left
- Select "Settings"

---

### Recommended Settings

Search for these settings and adjust:

**1. Auto Save**
- Search: "Auto Save"
- Set to: "afterDelay"
- This auto-saves your files!

**2. Format On Save**
- Search: "Format On Save"
- Check the box
- Automatically formats code when you save

**3. Tab Size**
- Search: "Tab Size"
- Set to: 4
- Python standard is 4 spaces

**4. Insert Spaces**
- Search: "Insert Spaces"
- Make sure it's checked
- Use spaces instead of tabs

**5. Python Path**
- Search: "Python: Default Interpreter Path"
- Should automatically detect your Python installation

---

## Understanding the VS Code Interface

```
┌─────────────────────────────────────────────────────┐
│ Menu Bar (File, Edit, View, etc.)                  │
├──────┬──────────────────────────────────────────────┤
│      │  Editor Area                                 │
│ S    │  (Your code goes here)                       │
│ i    │                                              │
│ d    │                                              │
│ e    │                                              │
│ b    │                                              │
│ a    ├──────────────────────────────────────────────┤
│ r    │  Terminal / Debug / Output                   │
│      │  (Bottom Panel)                              │
└──────┴──────────────────────────────────────────────┘
```

### Sidebar Icons (Left Side)

1. **Explorer** (Files) - Manage files and folders
2. **Search** - Find and replace across files
3. **Source Control** (Git) - Version control
4. **Run and Debug** - Debug your code
5. **Extensions** - Install and manage extensions

### Top Menu Bar

- **File:** Open, save, close files
- **Edit:** Undo, redo, find, replace
- **Selection:** Multi-cursor, select text
- **View:** Show/hide panels, command palette
- **Terminal:** Open integrated terminal

---

## Creating and Running Python Files

### Method 1: Using Explorer

1. Click "Explorer" icon in sidebar (or `Cmd+Shift+E` / `Ctrl+Shift+E`)
2. Click "Open Folder" and select your project folder
3. Right-click in Explorer → "New File"
4. Name it `hello.py`
5. Write your code:
   ```python
   print("Hello from VS Code!")
   ```
6. Save: `Cmd+S` (Mac) or `Ctrl+S` (Windows/Linux)

### Running Your Code

**Method 1: Using the Terminal**
1. Open terminal: `` Ctrl+` `` (backtick) or View → Terminal
2. Type: `python3 hello.py` (Mac/Linux) or `python hello.py` (Windows)
3. Press Enter

**Method 2: Run Button**
1. Click the ▶️ Play button in the top right
2. Or right-click in editor → "Run Python File in Terminal"

**Method 3: Code Runner Extension**
1. Right-click in editor → "Run Code"
2. Or press `Ctrl+Alt+N`

---

## Opening Projects in VS Code

### Open a Folder

**Method 1: From VS Code**
1. File → Open Folder
2. Select your project folder
3. Click "Open"

**Method 2: From Terminal**
```bash
cd path/to/your/project
code .
```

The `.` means "current directory"

---

## Using the Integrated Terminal

The terminal inside VS Code is super convenient!

### Open Terminal

- Menu: View → Terminal
- Shortcut: `` Ctrl+` `` (Control + backtick)
- Or: `Cmd+J` (Mac) / `Ctrl+J` (Windows/Linux) to toggle bottom panel

### Multiple Terminals

- Click `+` icon to open a new terminal
- Click trash icon to close terminal
- Click dropdown to switch between terminals

### Change Default Shell (Optional)

1. Click on shell name (bash, zsh, PowerShell)
2. Select "Select Default Profile"
3. Choose your preferred shell

---

## Keyboard Shortcuts - Essential Ones

### General

| Action | Mac | Windows/Linux |
|--------|-----|---------------|
| Command Palette | `Cmd+Shift+P` | `Ctrl+Shift+P` |
| Quick Open File | `Cmd+P` | `Ctrl+P` |
| Save | `Cmd+S` | `Ctrl+S` |
| Save All | `Cmd+Alt+S` | `Ctrl+K S` |
| Close Editor | `Cmd+W` | `Ctrl+W` |
| Settings | `Cmd+,` | `Ctrl+,` |
| Toggle Terminal | `` Ctrl+` `` | `` Ctrl+` `` |
| Toggle Sidebar | `Cmd+B` | `Ctrl+B` |

### Editing

| Action | Mac | Windows/Linux |
|--------|-----|---------------|
| Copy Line | `Shift+Alt+Down` | `Shift+Alt+Down` |
| Move Line Up/Down | `Alt+Up/Down` | `Alt+Up/Down` |
| Delete Line | `Cmd+Shift+K` | `Ctrl+Shift+K` |
| Comment Line | `Cmd+/` | `Ctrl+/` |
| Find | `Cmd+F` | `Ctrl+F` |
| Replace | `Cmd+Alt+F` | `Ctrl+H` |
| Multi-cursor | `Cmd+Alt+Up/Down` | `Ctrl+Alt+Up/Down` |

### Code

| Action | Mac | Windows/Linux |
|--------|-----|---------------|
| Go to Definition | `F12` | `F12` |
| Format Document | `Shift+Alt+F` | `Shift+Alt+F` |
| Rename Symbol | `F2` | `F2` |
| Run Python File | `Ctrl+Alt+N`* | `Ctrl+Alt+N`* |

*With Code Runner extension

---

## IntelliSense (Auto-completion)

As you type, VS Code will suggest completions:

```python
# Type "pri" and you'll see suggestions
pri...
  ├─ print()
  ├─ print_function
  └─ ...

# Use arrow keys to select, Enter to accept
```

**Trigger manually:** `Ctrl+Space`

---

## Working with Multiple Files

### Split Editor

1. Right-click on file tab → "Split Right" or "Split Down"
2. Or drag a tab to the side
3. Or: `Cmd+\` (Mac) / `Ctrl+\` (Windows/Linux)

### Switch Between Files

- `Cmd+P` (Mac) / `Ctrl+P` (Windows/Linux) → Type filename
- `Cmd+Tab` (Mac) / `Ctrl+Tab` (Windows/Linux) → Cycle through open files

---

## Debugging Python in VS Code

### Simple Debugging

1. Click next to line number to add a breakpoint (red dot)
2. Press `F5` or click "Run and Debug" in sidebar
3. Select "Python File"
4. Code will pause at breakpoint
5. Use debug toolbar to step through code

### Debug Controls

- **Continue** (`F5`): Run until next breakpoint
- **Step Over** (`F10`): Run current line
- **Step Into** (`F11`): Go into function
- **Step Out** (`Shift+F11`): Exit function
- **Restart** (`Cmd+Shift+F5`): Restart debugging
- **Stop** (`Shift+F5`): Stop debugging

---

## Useful Tips and Tricks

### 1. Command Palette

`Cmd+Shift+P` (Mac) / `Ctrl+Shift+P` (Windows/Linux)

Access to ALL VS Code commands. Just type what you want to do!

### 2. Quick File Navigation

`Cmd+P` / `Ctrl+P` → Type filename → Enter

### 3. Multi-cursor Editing

- `Cmd+D` / `Ctrl+D`: Select next occurrence of word
- `Cmd+Alt+Up/Down`: Add cursor above/below
- `Alt+Click`: Add cursor at click position

### 4. Zen Mode

View → Appearance → Zen Mode (or `Cmd+K Z`)

Distraction-free coding!

### 5. Minimap

The minimap on the right shows an overview of your code. You can:
- Click to jump to a section
- Disable it: Settings → "Editor: Minimap"

### 6. Breadcrumbs

Shows your current location in the file structure (top of editor).
Navigate through folders and functions.

---

## File Management in VS Code

### Create New File

- Explorer → Right-click → "New File"
- Or: `Cmd+N` / `Ctrl+N` (then save with `Cmd+S` / `Ctrl+S`)

### Create New Folder

- Explorer → Right-click → "New Folder"

### Delete Files

- Right-click → "Delete"
- **Warning:** This deletes the file from disk!

### Rename Files

- Right-click → "Rename"
- Or: Select file and press `F2`

---

## Opening Files from Terminal

If you added VS Code to PATH:

```bash
# Open current directory in VS Code
code .

# Open specific file
code filename.py

# Open specific folder
code /path/to/folder

# Open multiple files
code file1.py file2.py

# Open and go to specific line
code -g filename.py:25
```

---

## Common Issues and Solutions

### Python Not Found

**Solution:**
1. Make sure Python is installed
2. Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
3. Type "Python: Select Interpreter"
4. Choose your Python installation

### Code Runner Not Working

**Solution:**
1. Check that Code Runner extension is installed
2. Make sure Python is in your PATH
3. Restart VS Code

### IntelliSense Not Working

**Solution:**
1. Make sure Python extension is installed
2. Select correct Python interpreter
3. Reload VS Code: Command Palette → "Reload Window"

### Terminal Not Opening

**Solution:**
1. Try `` Cmd+J `` / `` Ctrl+J `` to toggle panel
2. View → Terminal
3. Restart VS Code

---

## Your First Python Project in VS Code

Let's create a simple project:

**Step 1: Create Project Folder**
```bash
cd Desktop
mkdir my_python_project
cd my_python_project
code .
```

**Step 2: Create Files**
Create these files:
- `main.py` - Your main program
- `utils.py` - Helper functions
- `README.md` - Project description

**Step 3: Write Code**

`utils.py`:
```python
def greet(name):
    return f"Hello, {name}!"

def add(a, b):
    return a + b
```

`main.py`:
```python
from utils import greet, add

# Use functions from utils.py
message = greet("World")
print(message)

result = add(5, 3)
print(f"5 + 3 = {result}")
```

**Step 4: Run**
```bash
python main.py
```

---

## Customization

### Change Font

Settings → Search "Font Family"
- Popular coding fonts: Fira Code, JetBrains Mono, Consolas

### Change Font Size

Settings → Search "Font Size"
- Default is 14, adjust to your preference

### Enable Font Ligatures (Optional)

Settings → Search "Font Ligatures"
- Makes `==`, `=>`, `!=` look fancier

---

## VS Code Workspace

Save your project settings:

1. File → Save Workspace As
2. Creates a `.code-workspace` file
3. Stores settings, extensions, and open files
4. Double-click to reopen entire workspace

---

## Staying Organized

### Folder Structure

```
my_project/
├── src/              # Source code
│   ├── main.py
│   └── utils.py
├── tests/            # Test files
│   └── test_utils.py
├── data/             # Data files
├── docs/             # Documentation
└── README.md         # Project info
```

### Use Workspaces

Group related projects in one workspace for easy access.

---

## Learning More

### Built-in Help

- Help → Welcome
- Help → Interactive Playground
- Help → Keyboard Shortcut Reference

### Official Resources

- [VS Code Docs](https://code.visualstudio.com/docs)
- [Python in VS Code](https://code.visualstudio.com/docs/python/python-tutorial)
- [Keyboard Shortcuts PDF](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf)

---

## Key Takeaways

- VS Code is a powerful, free code editor
- Essential extensions: Python, Pylance
- Learn keyboard shortcuts to work faster
- Use integrated terminal for convenience
- IntelliSense helps you write code faster
- Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) is your friend
- Practice and explore to discover more features

---

## What's Next?

Now that you have VS Code set up:
1. Install and configure Jupyter Notebooks
2. Learn Git integration in VS Code
3. Start building Python projects
4. Explore more extensions based on your needs

**Happy coding in VS Code!**

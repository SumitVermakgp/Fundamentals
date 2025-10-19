# Terminal Basics

## What is a Terminal?

The terminal (also called command line, console, or shell) is a text-based interface to your computer. Instead of clicking buttons and icons, you type commands to tell your computer what to do.

### Why Use the Terminal?

- **Powerful:** Access features not available in graphical interfaces
- **Efficient:** Do complex tasks with simple commands
- **Professional:** Most development tools use the terminal
- **Automation:** Run scripts and automate repetitive tasks

Think of it as having a direct conversation with your computer instead of pointing and clicking.

---

## How to Open the Terminal

### macOS (Mac)

**Method 1: Spotlight Search**
1. Press `Cmd + Space` (⌘ + Space)
2. Type "Terminal"
3. Press `Enter`

**Method 2: Finder**
1. Open Finder
2. Go to Applications → Utilities
3. Double-click on Terminal

**Your terminal prompt will look like:**
```
YourName@MacBook ~ %
```

---

### Windows

**Method 1: Command Prompt**
1. Press `Windows Key + R`
2. Type "cmd"
3. Press `Enter`

**Method 2: PowerShell (Recommended)**
1. Press `Windows Key + X`
2. Select "Windows PowerShell" or "Terminal"

**Method 3: Search**
1. Click Start menu
2. Type "cmd" or "PowerShell"
3. Press `Enter`

**Your terminal prompt will look like:**
```
C:\Users\YourName>
```

**Note:** For better Python experience on Windows, consider installing Git Bash or using WSL (Windows Subsystem for Linux).

---

### Linux (Ubuntu/Debian)

**Method 1: Keyboard Shortcut**
- Press `Ctrl + Alt + T`

**Method 2: Application Menu**
1. Click on "Applications" or "Activities"
2. Type "Terminal"
3. Click on Terminal icon

**Your terminal prompt will look like:**
```
username@hostname:~$
```

---

## Understanding the Terminal Prompt

When you open the terminal, you'll see a prompt. Here's what it means:

### macOS/Linux:
```
john@macbook ~/Desktop $
│    │       │         │
│    │       │         └─ Prompt symbol (ready for command)
│    │       └─────────── Current location
│    └─────────────────── Computer name
└──────────────────────── Your username
```

### Windows:
```
C:\Users\John>
│   │     │   │
│   │     │   └─ Prompt symbol
│   │     └───── Your username folder
│   └─────────── Users directory
└─────────────── C: drive
```

---

## Essential Terminal Commands

### 1. pwd - Print Working Directory
**What it does:** Shows your current location

**macOS/Linux:**
```bash
pwd
```

**Output example:**
```
/Users/john/Desktop
```

**Windows (PowerShell):**
```bash
pwd
# or
cd
```

**Output example:**
```
C:\Users\john\Desktop
```

---

### 2. ls - List Files and Folders
**What it does:** Shows all files and folders in current directory

**macOS/Linux:**
```bash
ls
```

**Output example:**
```
Documents    Downloads    Pictures    Projects
file1.txt    file2.py     notes.md
```

**More useful options:**
```bash
ls -l        # Detailed list view
ls -a        # Show hidden files (start with .)
ls -la       # Detailed list with hidden files
```

**Windows (Command Prompt):**
```bash
dir
```

**Windows (PowerShell):**
```bash
ls
# or
dir
```

---

### 3. cd - Change Directory
**What it does:** Move to a different folder

**All platforms:**
```bash
cd Documents          # Go into Documents folder
cd ..                 # Go up one level (to parent folder)
cd ../..              # Go up two levels
cd ~                  # Go to home directory (macOS/Linux)
cd /                  # Go to root directory (macOS/Linux)
cd C:\                # Go to C: drive root (Windows)
```

**Examples:**
```bash
# Navigate to Desktop
cd Desktop

# Navigate to a specific project
cd Desktop/Projects/MyFirstProject

# Go back to previous directory
cd ..

# Go to home directory
cd ~                  # macOS/Linux
cd C:\Users\YourName  # Windows
```

**Pro Tip:** Use `Tab` key to autocomplete folder names!

---

### 4. mkdir - Make Directory
**What it does:** Creates a new folder

**All platforms:**
```bash
mkdir my_new_folder
mkdir "Folder With Spaces"    # Use quotes for names with spaces
mkdir -p projects/python/app  # Create nested folders (macOS/Linux)
```

**Examples:**
```bash
mkdir python_projects
cd python_projects
mkdir project1 project2 project3  # Create multiple folders
```

---

### 5. touch - Create a File
**What it does:** Creates a new empty file

**macOS/Linux:**
```bash
touch filename.txt
touch hello.py
touch file1.txt file2.txt file3.txt  # Create multiple files
```

**Windows (PowerShell):**
```bash
New-Item filename.txt -ItemType File
# or
echo $null >> filename.txt
# or using Command Prompt
type nul > filename.txt
```

---

### 6. cat - View File Contents
**What it does:** Displays the contents of a file

**macOS/Linux:**
```bash
cat filename.txt
```

**Windows (PowerShell):**
```bash
cat filename.txt
# or
Get-Content filename.txt
# or using Command Prompt
type filename.txt
```

---

### 7. cp - Copy Files
**What it does:** Makes a copy of a file or folder

**macOS/Linux:**
```bash
cp file1.txt file2.txt           # Copy file
cp -r folder1 folder2            # Copy folder and contents
```

**Windows (PowerShell):**
```bash
cp file1.txt file2.txt
Copy-Item file1.txt file2.txt
# or Command Prompt
copy file1.txt file2.txt
```

---

### 8. mv - Move or Rename Files
**What it does:** Moves or renames files and folders

**macOS/Linux:**
```bash
mv oldname.txt newname.txt       # Rename file
mv file.txt Documents/           # Move file to Documents
```

**Windows (PowerShell):**
```bash
mv oldname.txt newname.txt
Move-Item oldname.txt newname.txt
# or Command Prompt
move oldname.txt newname.txt
ren oldname.txt newname.txt      # Rename only
```

---

### 9. rm - Remove Files
**What it does:** Deletes files or folders

**macOS/Linux:**
```bash
rm file.txt                      # Delete file
rm -r folder_name                # Delete folder and contents
rm -rf folder_name               # Force delete (be careful!)
```

**Windows (PowerShell):**
```bash
rm file.txt
Remove-Item file.txt
# or Command Prompt
del file.txt
rmdir folder_name                # Delete folder
```

**WARNING:** Be very careful with `rm` - deleted files usually can't be recovered!

---

### 10. clear - Clear Terminal Screen
**What it does:** Clears all text from terminal

**macOS/Linux:**
```bash
clear
```

**Windows (Command Prompt):**
```bash
cls
```

**Windows (PowerShell):**
```bash
clear
# or
cls
```

---

## Quick Reference Table

| Task | macOS/Linux | Windows (CMD) | Windows (PS) |
|------|-------------|---------------|--------------|
| Show location | `pwd` | `cd` | `pwd` or `cd` |
| List files | `ls` | `dir` | `ls` or `dir` |
| Change folder | `cd folder` | `cd folder` | `cd folder` |
| Create folder | `mkdir name` | `mkdir name` | `mkdir name` |
| Create file | `touch file.txt` | `type nul > file.txt` | `New-Item file.txt` |
| View file | `cat file.txt` | `type file.txt` | `cat file.txt` |
| Copy file | `cp old new` | `copy old new` | `cp old new` |
| Move/rename | `mv old new` | `move old new` | `mv old new` |
| Delete file | `rm file` | `del file` | `rm file` |
| Clear screen | `clear` | `cls` | `clear` or `cls` |
| Go up one level | `cd ..` | `cd ..` | `cd ..` |
| Home directory | `cd ~` | `cd %USERPROFILE%` | `cd ~` |

---

## Practical Exercise: Create a Project Structure

Let's practice by creating a folder structure for a project:

```bash
# 1. Check where you are
pwd

# 2. Go to Desktop (or wherever you prefer)
cd Desktop

# 3. Create a project folder
mkdir my_first_project

# 4. Go into that folder
cd my_first_project

# 5. Create some subfolders
mkdir code data documents

# 6. List to see what you created
ls

# 7. Create a Python file in the code folder
cd code
touch hello.py      # macOS/Linux
# OR
New-Item hello.py   # Windows PowerShell

# 8. Go back to project root
cd ..

# 9. See the full structure
ls -la              # macOS/Linux
ls                  # Windows
```

---

## Useful Tips and Tricks

### 1. Autocomplete with Tab
Type the first few letters and press `Tab` to autocomplete:
```bash
cd Desk[Tab]  → cd Desktop/
```

### 2. Command History
- Press `↑` (up arrow) to see previous commands
- Press `↓` (down arrow) to go forward in history

### 3. Cancel a Command
Press `Ctrl + C` to stop a running command

### 4. Copy and Paste
- **macOS:** `Cmd + C` to copy, `Cmd + V` to paste
- **Windows:** `Ctrl + C` to copy, `Ctrl + V` to paste (in PowerShell)
- **Linux:** `Ctrl + Shift + C` to copy, `Ctrl + Shift + V` to paste

### 5. View Command History
```bash
history            # macOS/Linux
doskey /history    # Windows CMD
history            # Windows PowerShell
```

---

## Special Characters

| Symbol | Meaning | Example |
|--------|---------|---------|
| `~` | Home directory | `cd ~` |
| `.` | Current directory | `./script.py` |
| `..` | Parent directory | `cd ..` |
| `/` | Path separator (Mac/Linux) | `cd Desktop/Projects` |
| `\` | Path separator (Windows) | `cd Desktop\Projects` |
| `*` | Wildcard (any characters) | `rm *.txt` |
| `>` | Redirect output to file | `echo "hi" > file.txt` |
| `>>` | Append output to file | `echo "hi" >> file.txt` |

---

## Common Mistakes to Avoid

1. **Case Sensitivity (macOS/Linux):**
   - `Desktop` is different from `desktop`
   - Windows is NOT case-sensitive

2. **Spaces in Names:**
   - Use quotes: `cd "My Folder"`
   - Or escape spaces: `cd My\ Folder` (macOS/Linux)

3. **Wrong Slash:**
   - macOS/Linux use `/`
   - Windows uses `\` (but PowerShell accepts both)

4. **Deleting Without Thinking:**
   - There's no recycle bin for `rm`
   - Always double-check before deleting

---

## Getting Help

Most commands have built-in help:

**macOS/Linux:**
```bash
man ls          # Manual for ls command
ls --help       # Quick help
```

**Windows:**
```bash
ls -?           # PowerShell help
help dir        # CMD help
```

---

## Practice Challenges

Try these on your own:

1. Create a folder called `terminal_practice` on your Desktop
2. Navigate into it
3. Create three folders: `python`, `data`, `notes`
4. Create a file called `readme.txt` in the `notes` folder
5. List all contents to verify
6. Navigate back to Desktop
7. List all items on Desktop to see your new folder

---

## What's Next?

Now that you know how to navigate and manage files using the terminal, you're ready to:
- Install and run Python
- Use programming tools
- Work with Git and GitHub
- Execute scripts and programs

The terminal is your gateway to becoming a developer - practice these commands until they feel natural!

---

## Key Takeaways

- The terminal is a powerful text-based interface to your computer
- Basic commands: `pwd`, `ls`, `cd`, `mkdir`, `touch`, `rm`, `cp`, `mv`
- Use `Tab` for autocomplete and `↑` for command history
- Practice makes perfect - the more you use it, the easier it gets
- Don't be afraid to experiment (just be careful with `rm`!)

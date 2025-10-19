# Git & GitHub Workflow - Version Control for Beginners

## What is Git?

Git is a **version control system** - software that tracks changes to your files over time. Think of it as a "time machine" for your code.

### Why Use Git?

- **Track Changes:** See what changed, when, and by whom
- **Undo Mistakes:** Go back to any previous version
- **Collaboration:** Multiple people can work on the same project
- **Backup:** Your code is safely stored
- **Experimentation:** Try new features without breaking working code

### Real-World Analogy

Imagine writing an essay:
- **Without Git:** essay_final.docx, essay_final_v2.docx, essay_final_FINAL.docx
- **With Git:** One file, complete history of all changes, can go back to any version

---

## What is GitHub?

GitHub is a website that hosts Git repositories (projects) in the cloud.

### Git vs GitHub

- **Git:** The tool (version control system) - works on your computer
- **GitHub:** The platform (hosting service) - stores code online

**Analogy:**
- Git = Your photo editing software
- GitHub = Instagram (where you share photos)

### Why Use GitHub?

- **Backup:** Code stored in the cloud
- **Collaboration:** Work with others
- **Portfolio:** Showcase your projects
- **Open Source:** Contribute to or use others' code
- **Integration:** Works with many development tools

---

## Installing Git

### Check if Git is Already Installed

```bash
git --version
```

If you see a version number (e.g., `git version 2.39.0`), you're good to go!

---

### Installing Git - macOS

**Method 1: Using Xcode Command Line Tools**

```bash
xcode-select --install
```

A dialog will appear - click "Install"

**Method 2: Using Homebrew**

```bash
brew install git
```

**Verify:**
```bash
git --version
```

---

### Installing Git - Windows

**Step 1: Download**
1. Go to [git-scm.com/download/win](https://git-scm.com/download/win)
2. Download the installer
3. Run the `.exe` file

**Step 2: Installation Options**
- Select: "Git from the command line and also from 3rd-party software"
- Select: "Use the OpenSSL library"
- Select: "Checkout Windows-style, commit Unix-style line endings"
- Select: "Use MinTTY"
- Check: "Enable Git Credential Manager"

**Verify:**
Open Command Prompt or PowerShell:
```bash
git --version
```

---

### Installing Git - Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install git
```

**Verify:**
```bash
git --version
```

---

## First-Time Git Setup

Before using Git, configure your name and email. These appear in your commit history.

```bash
# Set your name
git config --global user.name "Your Name"

# Set your email (use the same email as your GitHub account)
git config --global user.email "your.email@example.com"

# Verify settings
git config --list
```

**Optional but recommended:**

```bash
# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set default editor (VS Code)
git config --global core.editor "code --wait"

# Enable colored output
git config --global color.ui auto
```

---

## Core Git Concepts

### Repository (Repo)

A folder that Git is tracking. Contains all your files and the complete history.

### Commit

A snapshot of your project at a specific point in time. Like a save point in a video game.

### Branch

A separate line of development. Like parallel universes for your code.

```
main branch:    A --- B --- C --- D
                      \
feature branch:        X --- Y
```

### Remote

A version of your repository hosted on the internet (like GitHub).

---

## Basic Git Workflow

The typical workflow looks like this:

```
1. Make changes to files
2. Stage the changes (prepare to save)
3. Commit the changes (save with a message)
4. Push to GitHub (upload)
```

---

## Creating Your First Repository

### Method 1: Start a New Local Repository

```bash
# Navigate to your project folder
cd Desktop
mkdir my_first_project
cd my_first_project

# Initialize Git repository
git init

# Check status
git status
```

You should see: `On branch main` (or master)

---

### Method 2: Clone from GitHub

```bash
# Clone a repository from GitHub
git clone https://github.com/username/repository-name.git

# Navigate into the cloned repository
cd repository-name
```

---

## Essential Git Commands

### git status

Shows the current state of your repository.

```bash
git status
```

**Output tells you:**
- Which branch you're on
- Which files are modified
- Which files are staged
- Which files are untracked

**Use this command frequently!**

---

### git add

Stage files for commit (prepare them to be saved).

```bash
# Add a specific file
git add filename.py

# Add multiple files
git add file1.py file2.py

# Add all files in current directory
git add .

# Add all Python files
git add *.py
```

**Staging Area** is like a shopping cart - you add items before checking out (committing).

---

### git commit

Save staged changes with a descriptive message.

```bash
# Commit with message
git commit -m "Add user login feature"

# Commit with detailed message
git commit -m "Add user login feature" -m "Implemented authentication using JWT tokens. Added login and logout endpoints."
```

**Good commit messages:**
- Clear and descriptive
- Present tense ("Add" not "Added")
- Start with a verb
- Short (50 characters or less for first line)

**Examples:**
```bash
git commit -m "Add password validation"
git commit -m "Fix typo in welcome message"
git commit -m "Update README with installation instructions"
git commit -m "Remove unused imports"
```

---

### git log

View commit history.

```bash
# View full log
git log

# View compact log
git log --oneline

# View last 5 commits
git log -5

# View with graph
git log --graph --oneline --all
```

**Output example:**
```
commit a1b2c3d4... (HEAD -> main)
Author: Your Name <your.email@example.com>
Date:   Mon Jan 15 10:30:00 2024

    Add user login feature
```

**Exit log view:** Press `Q`

---

### Basic Workflow Example

```bash
# 1. Check status
git status

# 2. Create a new file
echo "print('Hello, Git!')" > hello.py

# 3. Check status again (file is untracked)
git status

# 4. Stage the file
git add hello.py

# 5. Check status (file is staged)
git status

# 6. Commit the file
git commit -m "Add hello.py script"

# 7. View history
git log --oneline
```

---

## Working with GitHub

### Creating a GitHub Account

1. Go to [github.com](https://github.com)
2. Click "Sign up"
3. Enter email, password, and username
4. Verify your email
5. Choose the free plan

---

### Creating a Repository on GitHub

**Method 1: Via Website**

1. Log in to GitHub
2. Click the `+` icon (top right) → "New repository"
3. Fill in details:
   - **Repository name:** my-first-project
   - **Description:** My first Python project
   - **Public or Private:** Choose based on preference
   - **Add README:** Check this box (optional)
   - **Add .gitignore:** Select "Python"
   - **License:** MIT (optional)
4. Click "Create repository"

---

### Connecting Local Repository to GitHub

**If you already have a local repository:**

```bash
# Add remote connection
git remote add origin https://github.com/your-username/repository-name.git

# Verify remote
git remote -v

# Push to GitHub
git push -u origin main
```

**If you're starting from a GitHub repository:**

```bash
# Clone the repository
git clone https://github.com/your-username/repository-name.git
cd repository-name
```

---

## Git Push, Pull, and Fetch

### git push

Upload your local commits to GitHub.

```bash
# Push to remote repository
git push origin main

# After first push with -u, you can use:
git push
```

**What happens:**
Your local commits are uploaded to GitHub.

---

### git pull

Download and merge changes from GitHub to your local repository.

```bash
# Pull changes from remote
git pull origin main

# Or simply:
git pull
```

**When to use:**
- Before starting work (get latest changes)
- When collaborating with others

---

### git fetch

Download changes from GitHub but don't merge them.

```bash
git fetch origin
```

**Difference:**
- `git fetch`: Download changes (safe, doesn't change your files)
- `git pull`: Download and merge changes (git fetch + git merge)

---

## Complete Workflow Example

### Scenario: Create a Python Project and Push to GitHub

**Step 1: Create Project Locally**

```bash
# Create and navigate to project folder
cd Desktop
mkdir python_calculator
cd python_calculator

# Initialize Git
git init

# Create project files
echo "# Python Calculator" > README.md
echo "def add(a, b):\n    return a + b" > calculator.py

# Create .gitignore
echo "__pycache__/\n*.pyc\n.venv/" > .gitignore
```

**Step 2: First Commit**

```bash
# Check status
git status

# Stage all files
git add .

# Commit
git commit -m "Initial commit: Add calculator with add function"
```

**Step 3: Create GitHub Repository**

1. Go to GitHub and create a new repository called "python-calculator"
2. Don't initialize with README (you already have one)

**Step 4: Connect and Push**

```bash
# Add remote
git remote add origin https://github.com/your-username/python-calculator.git

# Push to GitHub
git push -u origin main
```

**Step 5: Make Changes**

```bash
# Edit calculator.py - add subtract function
echo "def subtract(a, b):\n    return a - b" >> calculator.py

# Check what changed
git status

# Stage changes
git add calculator.py

# Commit
git commit -m "Add subtract function"

# Push to GitHub
git push
```

---

## Branching and Merging

### What are Branches?

Branches let you work on new features without affecting the main code.

```
main:     A --- B --- C --- E (merge)
                \           /
feature:         X --- Y --
```

### Creating and Using Branches

```bash
# Create a new branch
git branch feature-multiply

# Switch to the branch
git checkout feature-multiply

# Or create and switch in one command
git checkout -b feature-multiply

# See all branches
git branch

# Make changes and commit
echo "def multiply(a, b):\n    return a * b" >> calculator.py
git add calculator.py
git commit -m "Add multiply function"

# Switch back to main
git checkout main

# Merge feature into main
git merge feature-multiply

# Delete the feature branch (optional)
git branch -d feature-multiply
```

---

## Viewing Changes

### git diff

See what changed in files.

```bash
# See unstaged changes
git diff

# See staged changes
git diff --staged

# See changes in a specific file
git diff filename.py

# Compare branches
git diff main feature-branch
```

---

## Undoing Changes

### Unstage a File

```bash
# Unstage a specific file
git reset HEAD filename.py

# Or in newer Git:
git restore --staged filename.py
```

### Discard Changes in Working Directory

```bash
# Discard changes in a specific file
git checkout -- filename.py

# Or in newer Git:
git restore filename.py
```

### Amend Last Commit

```bash
# Modify the last commit (add more changes or fix message)
git add forgotten_file.py
git commit --amend -m "Updated commit message"
```

**Warning:** Only amend commits that haven't been pushed!

---

## .gitignore File

Tells Git which files to ignore (not track).

### Common Python .gitignore

```
# Byte-compiled files
__pycache__/
*.pyc
*.pyo

# Virtual environment
venv/
env/
.venv/

# IDE files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db

# Project-specific
*.log
.env
secrets.txt
```

Create `.gitignore` in your repository root:

```bash
# Create .gitignore
touch .gitignore

# Edit it with VS Code
code .gitignore

# Add and commit
git add .gitignore
git commit -m "Add .gitignore file"
```

---

## Cloning and Forking

### Cloning

Download a copy of a repository.

```bash
git clone https://github.com/username/repository.git
```

### Forking

Create your own copy of someone else's repository on GitHub.

1. Go to the repository on GitHub
2. Click "Fork" button (top right)
3. GitHub creates a copy under your account
4. Clone your fork:
   ```bash
   git clone https://github.com/your-username/repository.git
   ```

---

## Collaborating with Others

### Adding Collaborators

1. Go to your repository on GitHub
2. Settings → Collaborators
3. Click "Add people"
4. Enter their GitHub username or email
5. They can now push to your repository

### Pull Requests (PRs)

A way to propose changes to a repository.

**Workflow:**
1. Fork the repository
2. Clone your fork
3. Create a new branch
4. Make changes and commit
5. Push to your fork
6. On GitHub, click "New Pull Request"
7. Describe your changes
8. Submit for review
9. Repository owner reviews and merges

---

## Common Scenarios

### Scenario 1: Daily Workflow

```bash
# Morning: Get latest changes
git pull

# Work on your code
# ... make changes ...

# Check what changed
git status
git diff

# Stage and commit
git add .
git commit -m "Implement feature X"

# Push to GitHub
git push
```

---

### Scenario 2: Work on a New Feature

```bash
# Create feature branch
git checkout -b feature-awesome-feature

# Work on the feature
# ... make changes ...

# Commit changes
git add .
git commit -m "Add awesome feature"

# Push feature branch to GitHub
git push -u origin feature-awesome-feature

# On GitHub, create a Pull Request

# After review and merge, update main locally
git checkout main
git pull

# Delete feature branch
git branch -d feature-awesome-feature
```

---

### Scenario 3: Fix a Mistake in Last Commit

```bash
# Oops, forgot to add a file
git add forgotten_file.py
git commit --amend --no-edit

# Or change the commit message
git commit --amend -m "Better commit message"
```

---

## GitHub Features

### README.md

The face of your project. Written in Markdown.

```markdown
# Project Title

Brief description of what this project does.

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```python
from calculator import add
result = add(5, 3)
```

## Contributing

Pull requests are welcome!

## License

MIT
```

### Issues

Track bugs, feature requests, and tasks.

1. Go to repository on GitHub
2. Click "Issues" tab
3. Click "New Issue"
4. Describe the problem or suggestion
5. Submit

### GitHub Pages

Host a website from your repository for free!

1. Settings → Pages
2. Select branch (usually `main`)
3. Select folder (usually `/root`)
4. Save
5. Your site will be at `https://username.github.io/repository-name`

---

## Git Cheat Sheet

### Setup
```bash
git config --global user.name "Name"
git config --global user.email "email"
```

### Create
```bash
git init                          # Initialize repository
git clone <url>                   # Clone repository
```

### Status & History
```bash
git status                        # Check status
git log                           # View history
git log --oneline                 # Compact history
git diff                          # See changes
```

### Stage & Commit
```bash
git add <file>                    # Stage file
git add .                         # Stage all
git commit -m "message"           # Commit
git commit --amend                # Amend last commit
```

### Branches
```bash
git branch                        # List branches
git branch <name>                 # Create branch
git checkout <name>               # Switch branch
git checkout -b <name>            # Create & switch
git merge <branch>                # Merge branch
git branch -d <name>              # Delete branch
```

### Remote
```bash
git remote add origin <url>       # Add remote
git remote -v                     # View remotes
git push -u origin main           # Push to remote
git push                          # Push (after -u)
git pull                          # Pull from remote
git fetch                         # Fetch (don't merge)
```

### Undo
```bash
git restore <file>                # Discard changes
git restore --staged <file>       # Unstage file
git reset HEAD~1                  # Undo last commit (keep changes)
git reset --hard HEAD~1           # Undo last commit (discard changes)
```

---

## Best Practices

### 1. Commit Often

Make small, focused commits. It's easier to:
- Understand what changed
- Find bugs
- Revert if needed

### 2. Write Good Commit Messages

```bash
# Good
git commit -m "Fix login button alignment"
git commit -m "Add email validation to signup form"

# Bad
git commit -m "fixed stuff"
git commit -m "changes"
```

### 3. Pull Before Push

Always get the latest changes before pushing:

```bash
git pull
# resolve any conflicts
git push
```

### 4. Use Branches for Features

Don't work directly on `main`. Create feature branches.

### 5. Review Before Commit

```bash
git status
git diff
# make sure you're committing what you want
git add .
git commit -m "..."
```

### 6. Keep .gitignore Updated

Don't commit:
- Passwords or secrets
- Large files
- Generated files (like `__pycache__`)
- IDE-specific files

---

## Troubleshooting

### Problem: "Permission denied (publickey)"

**Solution:** Set up SSH keys or use HTTPS URLs

```bash
# Use HTTPS instead
git remote set-url origin https://github.com/username/repo.git
```

### Problem: "Merge Conflict"

**Solution:**
1. Open conflicted files
2. Look for conflict markers:
   ```
   <<<<<<< HEAD
   your changes
   =======
   their changes
   >>>>>>> branch-name
   ```
3. Edit to resolve
4. Remove conflict markers
5. `git add <file>`
6. `git commit`

### Problem: Accidentally Committed Sensitive Data

**Solution:**
1. Remove from file immediately
2. Commit the removal
3. For complete history removal, see GitHub docs on "Removing sensitive data"

### Problem: Need to Undo Last Push

**Avoid this!** But if necessary:
```bash
git revert HEAD
git push
```

---

## Resources

### Official Documentation
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)

### Interactive Learning
- [Learn Git Branching](https://learngitbranching.js.org/) - Interactive tutorial
- [GitHub Learning Lab](https://lab.github.com/)

### Cheat Sheets
- [Git Cheat Sheet (GitHub)](https://education.github.com/git-cheat-sheet-education.pdf)
- [Interactive Git Cheatsheet](https://ndpsoftware.com/git-cheatsheet.html)

---

## Key Takeaways

- **Git:** Version control system (tracks changes)
- **GitHub:** Online platform for hosting Git repositories
- **Basic workflow:** Add → Commit → Push
- **Branches:** Work on features without affecting main code
- **Collaborate:** Clone, fork, and pull requests
- **Commit often** with clear messages
- **Always pull before push**
- **Use .gitignore** to exclude unwanted files

**Git is essential for modern software development. Practice regularly and it will become second nature!**

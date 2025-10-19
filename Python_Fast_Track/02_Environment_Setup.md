# Python Environment Setup - Best Practices for Developers

## Virtual Environments

**Why?** Isolate project dependencies, avoid conflicts between projects.

### venv (Built-in, Recommended)

```bash
# Create virtual environment
python3 -m venv venv

# Activate
source venv/bin/activate          # macOS/Linux
venv\Scripts\activate            # Windows

# Deactivate
deactivate

# Delete (just remove the folder)
rm -rf venv
```

### Alternative: virtualenv

```bash
pip install virtualenv
virtualenv venv
```

### Alternative: conda

```bash
# If using Anaconda
conda create -n myenv python=3.11
conda activate myenv
conda deactivate
```

---

## Package Management

### pip (Python Package Installer)

```bash
# Install package
pip install requests

# Install specific version
pip install requests==2.28.0

# Install from requirements.txt
pip install -r requirements.txt

# Uninstall
pip uninstall requests

# Upgrade
pip install --upgrade requests

# List installed packages
pip list

# Show package info
pip show requests

# Create requirements.txt
pip freeze > requirements.txt
```

### requirements.txt

```txt
# Basic format
requests==2.28.0
pandas>=1.5.0
numpy

# With comments
requests==2.28.0  # HTTP library
pandas>=1.5.0     # Data manipulation
numpy             # Numerical computing

# From git
git+https://github.com/user/repo.git@branch

# With extras
flask[async]
```

### pyproject.toml (Modern Approach)

```toml
[build-system]
requires = ["setuptools>=45", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "myproject"
version = "0.1.0"
dependencies = [
    "requests>=2.28.0",
    "pandas>=1.5.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "black>=22.0",
    "flake8>=5.0",
]
```

```bash
# Install project
pip install -e .

# Install with dev dependencies
pip install -e ".[dev]"
```

---

## Project Structure

### Basic Python Project

```
myproject/
├── .git/
├── .gitignore
├── venv/                 # Virtual environment (not committed)
├── src/
│   └── myproject/
│       ├── __init__.py
│       ├── main.py
│       └── utils.py
├── tests/
│   ├── __init__.py
│   └── test_utils.py
├── docs/
├── requirements.txt
├── setup.py or pyproject.toml
└── README.md
```

### Package Structure

```
mypackage/
├── mypackage/
│   ├── __init__.py       # Makes it a package
│   ├── module1.py
│   ├── module2.py
│   └── subpackage/
│       ├── __init__.py
│       └── module3.py
├── tests/
├── setup.py
└── README.md
```

---

## Python Version Management

### pyenv (Recommended for macOS/Linux)

```bash
# Install pyenv
curl https://pyenv.run | bash

# List available Python versions
pyenv install --list

# Install specific version
pyenv install 3.11.5

# Set global Python version
pyenv global 3.11.5

# Set local version (for current directory)
pyenv local 3.11.5

# List installed versions
pyenv versions
```

### asdf (Alternative)

```bash
# Install asdf
git clone https://github.com/asdf-vm/asdf.git ~/.asdf

# Add Python plugin
asdf plugin add python

# Install Python
asdf install python 3.11.5

# Set version
asdf global python 3.11.5
```

---

## IDE Setup (VS Code)

### Essential Extensions

1. **Python** (Microsoft) - Language support
2. **Pylance** (Microsoft) - Fast language server
3. **Python Indent** - Auto-indentation
4. **autoDocstring** - Generate docstrings
5. **Better Comments** - Enhanced comments

### settings.json

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": false,
  "python.linting.flake8Enabled": true,
  "python.formatting.provider": "black",
  "editor.formatOnSave": true,
  "editor.rulers": [88],
  "files.exclude": {
    "**/__pycache__": true,
    "**/*.pyc": true
  }
}
```

---

## Code Quality Tools

### Black (Code Formatter)

```bash
pip install black

# Format file
black script.py

# Format directory
black src/

# Check without changing
black --check src/

# Diff
black --diff src/
```

**pyproject.toml:**
```toml
[tool.black]
line-length = 88
target-version = ['py311']
include = '\.pyi?$'
```

### Flake8 (Linter)

```bash
pip install flake8

# Run linter
flake8 src/

# Specific file
flake8 script.py
```

**.flake8:**
```ini
[flake8]
max-line-length = 88
extend-ignore = E203, W503
exclude = .git,__pycache__,venv
```

### isort (Import Sorter)

```bash
pip install isort

# Sort imports
isort script.py

# Check
isort --check-only src/
```

**pyproject.toml:**
```toml
[tool.isort]
profile = "black"
line_length = 88
```

### mypy (Type Checker)

```bash
pip install mypy

# Type check
mypy src/
```

**mypy.ini:**
```ini
[mypy]
python_version = 3.11
warn_return_any = True
warn_unused_configs = True
disallow_untyped_defs = True
```

### pre-commit (Git Hooks)

```bash
pip install pre-commit

# Create .pre-commit-config.yaml
```

**.pre-commit-config.yaml:**
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.1.0
    hooks:
      - id: black

  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
```

```bash
# Install hooks
pre-commit install

# Run manually
pre-commit run --all-files
```

---

## Testing Setup

### pytest

```bash
pip install pytest pytest-cov

# Run tests
pytest

# With coverage
pytest --cov=src

# Verbose
pytest -v

# Run specific test
pytest tests/test_utils.py::test_function_name
```

**pyproject.toml:**
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_functions = ["test_*"]
addopts = "-v --cov=src --cov-report=html"
```

---

## .gitignore for Python

```gitignore
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# C extensions
*.so

# Distribution / packaging
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# PyInstaller
*.manifest
*.spec

# Installer logs
pip-log.txt
pip-delete-this-directory.txt

# Unit test / coverage reports
htmlcov/
.tox/
.coverage
.coverage.*
.cache
nosetests.xml
coverage.xml
*.cover
.hypothesis/
.pytest_cache/

# Translations
*.mo
*.pot

# Django stuff:
*.log
local_settings.py
db.sqlite3

# Flask stuff:
instance/
.webassets-cache

# Scrapy stuff:
.scrapy

# Sphinx documentation
docs/_build/

# PyBuilder
target/

# Jupyter Notebook
.ipynb_checkpoints

# pyenv
.python-version

# celery beat schedule file
celerybeat-schedule

# SageMath parsed files
*.sage.py

# Environments
.env
.venv
env/
venv/
ENV/
env.bak/
venv.bak/

# Spyder project settings
.spyderproject
.spyproject

# Rope project settings
.ropeproject

# mkdocs documentation
/site

# mypy
.mypy_cache/
.dmypy.json
dmypy.json

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db
```

---

## Environment Variables

### .env File

```bash
# .env (never commit this!)
DATABASE_URL=postgresql://user:pass@localhost/db
API_KEY=your-secret-key
DEBUG=True
```

### python-dotenv

```bash
pip install python-dotenv
```

```python
# config.py
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")
API_KEY = os.getenv("API_KEY")
DEBUG = os.getenv("DEBUG", "False") == "True"
```

---

## Docker for Python

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Run
CMD ["python", "main.py"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/mydb
    volumes:
      - .:/app
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## Makefile (Task Runner)

```makefile
.PHONY: install test lint format clean run

install:
	python3 -m venv venv
	. venv/bin/activate && pip install -r requirements.txt

test:
	pytest

lint:
	flake8 src/
	mypy src/

format:
	black src/ tests/
	isort src/ tests/

clean:
	find . -type d -name __pycache__ -exec rm -r {} +
	find . -type f -name "*.pyc" -delete
	rm -rf .pytest_cache .mypy_cache .coverage htmlcov

run:
	python src/main.py
```

```bash
make install
make test
make format
```

---

## Quick Start Template

```bash
# 1. Create project directory
mkdir myproject && cd myproject

# 2. Initialize git
git init

# 3. Create virtual environment
python3 -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows

# 4. Create project structure
mkdir -p src/myproject tests docs
touch src/myproject/__init__.py
touch src/myproject/main.py
touch tests/__init__.py
touch README.md
touch requirements.txt
touch .gitignore

# 5. Install dev tools
pip install black flake8 isort mypy pytest pytest-cov

# 6. Create requirements.txt
pip freeze > requirements.txt

# 7. Initialize pre-commit (optional)
pip install pre-commit
# Create .pre-commit-config.yaml (see above)
pre-commit install

# 8. First commit
git add .
git commit -m "Initial project structure"
```

---

## Best Practices

1. **Always use virtual environments** - Never install packages globally
2. **Pin dependencies** - Use specific versions in production
3. **Use .gitignore** - Don't commit venv, __pycache__, .env
4. **Format code** - Use Black for consistency
5. **Type hints** - Use mypy for type checking
6. **Write tests** - Use pytest, aim for high coverage
7. **Document** - Write docstrings and README
8. **Use pre-commit hooks** - Catch issues before committing
9. **Environment variables** - Never hardcode secrets
10. **Follow PEP 8** - Python style guide

---

## Useful Commands Cheatsheet

```bash
# Virtual environment
python3 -m venv venv
source venv/bin/activate
deactivate

# Packages
pip install package
pip install -r requirements.txt
pip freeze > requirements.txt
pip list
pip show package

# Code quality
black .
flake8 .
isort .
mypy .

# Testing
pytest
pytest --cov
pytest -v -s

# Project
python setup.py install
pip install -e .
```

---

## Additional Tools

### Poetry (Modern Dependency Management)

```bash
# Install Poetry
curl -sSL https://install.python-poetry.org | python3 -

# Create project
poetry new myproject
cd myproject

# Add dependency
poetry add requests

# Add dev dependency
poetry add --dev pytest

# Install dependencies
poetry install

# Run in virtual environment
poetry run python script.py

# Activate shell
poetry shell
```

### pipx (Install CLI tools)

```bash
# Install pipx
python3 -m pip install --user pipx

# Install global tools
pipx install black
pipx install flake8
pipx install pytest

# Upgrade
pipx upgrade black
```

---

## Resources

- **Virtual Environments:** [docs.python.org/3/tutorial/venv.html](https://docs.python.org/3/tutorial/venv.html)
- **pip Documentation:** [pip.pypa.io](https://pip.pypa.io)
- **Black:** [black.readthedocs.io](https://black.readthedocs.io)
- **pytest:** [docs.pytest.org](https://docs.pytest.org)
- **Poetry:** [python-poetry.org](https://python-poetry.org)
- **PEP 8:** [pep8.org](https://pep8.org)

---

You're now ready to set up professional Python development environments!

# GitHub Workflow for Python Projects

##Project Structure

```
myproject/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions
├── src/
│   └── myproject/
│       ├── __init__.py
│       └── main.py
├── tests/
├── .gitignore
├── .pre-commit-config.yaml
├── README.md
├── requirements.txt
└── setup.py
```

## .gitignore for Python

```gitignore
__pycache__/
*.py[cod]
.venv/
venv/
*.egg-info/
.pytest_cache/
.coverage
htmlcov/
.env
```

## GitHub Actions CI/CD

**.github/workflows/ci.yml:**

```yaml
name: Python CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']

    steps:
    - uses: actions/checkout@v3

    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-cov black flake8

    - name: Lint with flake8
      run: flake8 src/ tests/

    - name: Format check with black
      run: black --check src/ tests/

    - name: Test with pytest
      run: pytest --cov=src --cov-report=xml

    - name: Upload coverage
      uses: codecov/codecov-action@v3
```

## Branch Strategy

```bash
# Main branches
main          # Production-ready code
develop       # Development branch

# Feature branches
git checkout -b feature/new-feature
# Work on feature
git add .
git commit -m "Add new feature"
git push origin feature/new-feature
# Create Pull Request on GitHub

# After PR approval
git checkout main
git pull
git merge feature/new-feature
git push
```

## Pull Request Template

Create `.github/pull_request_template.md`:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist
- [ ] Tests pass locally
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] No breaking changes
```

## Best Practices

1. **Use virtual environments** - Don't commit `venv/`
2. **Write tests** - CI should run tests automatically
3. **Use pre-commit hooks** - Catch issues before pushing
4. **Write good commit messages** - Clear and descriptive
5. **Review PRs** - Don't merge your own PRs
6. **Keep branches updated** - Merge main regularly
7. **Use GitHub Issues** - Track bugs and features
8. **Document code** - README, docstrings, comments

Quick workflow:

```bash
# Start work
git checkout -b feature-name
# Make changes
git add .
git commit -m "Descriptive message"
git push -u origin feature-name
# Create PR on GitHub
# After review and merge
git checkout main
git pull
git branch -d feature-name
```

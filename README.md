# Gauntlet Coding Guidelines

## Table of Contents

- [👋 Introduction](#-introduction)
- [🎨 Code Formatting](#-code-formatting)
- [🏷️ Naming Conventions](#️-naming-conventions)
- [📖 Documentation](#-documentation)
- [🛠️ Coding Practices](#️-coding-practices)
- [⚠️ Error Handling](#️-error-handling)
- [🧪 Testing](#-testing)
- [🌿 Version Control](#-version-control)
- [📦 Dependencies](#-dependencies)
- [🛡️ Security](#️-security)
- [⚡ Performance](#-performance)
- [⚙️ Recommended Tools](#️-recommended-tools)

## 👋 Introduction

Welcome to the Gauntlet Coding Guidelines

This application translates our standard coding guidelines into an accessible, interactive format. Consistent standards enhance code quality, streamline collaboration, and accelerate the delivery of reliable software.

### Primary Objective
To produce code that is clean, maintainable, and high-quality, fostering a development process that is both collaborative and efficient.

## 🎨 Code Formatting

### Formatting Rules

Consistent formatting is foundational for readability and collaboration.

- **Indentation:** Use 4 spaces per indentation level.
- **Line Length:** Maximum of 79 characters.
- **Blank Lines:** Two blank lines to separate top-level function and class definitions.
- **Imports:** Organize in groups: standard library, third-party, then local application imports, separated by blank lines.

#### Example:
```python
import os
import sys

import requests

from mymodule import MyClass, my_function


# Separate top-level function and class definitions with two blank lines
class MyClass:
    def __init__(self, value):
        self.value = value

    def display_value(self):
        print(self.value)


def my_function():
    print("This is a function")
```

**Why it matters:** Strict formatting reduces cognitive load. Developers can focus on logic rather than style, speeding up code reviews and onboarding.

## 🏷️ Naming Conventions

### Naming Conventions

Clear names make code self-documenting.

| Element Type   | Convention            | Example            |
|----------------|----------------------|-------------------|
| Variables      | snake_case           | my_variable       |
| Constants      | UPPER_SNAKE_CASE     | MAX_RETRIES       |
| Classes        | CamelCase            | MyClass           |
| Modules        | snake_case           | data_processor.py |
| Private Members| _single_leading_underscore | _internal_method |

#### Example:
```python
class MyClass:
    def __init__(self, my_var):
        self.my_var = my_var
        self._private_var = None # Private member

    def my_method(self):
        pass

    def _private_method(self): # Private method
        pass
```

## 📖 Documentation

### Documentation

Good documentation is crucial for maintainability and knowledge transfer.

- **Docstrings:** Use triple quotes for all public modules, classes, and functions. Describe purpose, arguments, and return values.
- **Comments:** Explain *why*, not what. Keep comments up-to-date with code changes. Outdated comments are worse than no comments.

#### Docstring Example:
```python
def add(a, b):
    """Calculate the sum of two numbers.

    Args:
        a (int): The first number.
        b (int): The second number.

    Returns:
        int: The sum of a and b.
    """
    # We use a direct return for performance, avoiding an intermediate variable.
    return a + b
```

## 🛠️ Coding Practices

### General Coding Practices

Principles for clean, efficient, and maintainable code.

- **Minimize Global Variables:** Pass data explicitly through functions. This improves testability and reduces side effects.
- **Use List Comprehensions:** Prefer them over 'for' loops for creating lists. They are more readable and often faster.
  ```python
  squares = [n * n for n in numbers]
  ```
- **Avoid "Magic Numbers":** Define unnamed numbers as named constants for clarity.
  ```python
  TIMEOUT_SECONDS = 30
  ```

### Core Principles: DRY & YAGNI

**DRY - Don't Repeat Yourself**
If you see duplicated code or logic, abstract it into a reusable function or class. This reduces bugs and maintenance overhead.

**YAGNI - You Aren't Gonna Need It**
Avoid adding functionality until it's actually required. This prevents over-engineering and keeps the codebase lean.

## ⚠️ Error Handling

### Robust Error Handling

Build resilient applications that handle failure gracefully.

- **Use Exceptions:** Manage and communicate errors using Python's standard exception mechanism.
- **Catch Specific Exceptions:** Avoid catching generic 'Exception'. This allows for precise error recovery and prevents masking unexpected bugs.

#### Example:
```python
try:
    with open('data.txt', 'r') as f:
        content = f.read()
except FileNotFoundError:
    print("Error: The file was not found.")
except PermissionError:
    print("Error: You do not have permission to read this file.")
```

**Why it matters:** Specific error handling makes applications more reliable and dramatically speeds up debugging by pinpointing the exact nature of a problem.

## 🧪 Testing

### Comprehensive Testing

Testing is integral to delivering stable, high-quality software.

- **Write Tests:** All code should be accompanied by tests using frameworks like 'unittest' or 'pytest'. Cover expected behavior and edge cases.
- **Aim for High Coverage:** Ensure tests exercise a substantial portion of the codebase, but don't sacrifice code readability for the sake of the metric.
- **Automate with CI:** Integrate tests into a Continuous Integration (CI) pipeline to run automatically on every change, providing immediate feedback on regressions.

#### Unittest Example:
```python
import unittest
from my_module import add

class TestAddFunction(unittest.TestCase):
    def test_add_positive_numbers(self):
        """Test adding two positive numbers."""
        self.assertEqual(add(1, 2), 3)

    def test_add_negative_numbers(self):
        """Test adding two negative numbers."""
        self.assertEqual(add(-1, -1), -2)
```

## 🌿 Version Control

### Effective Version Control (Git)

Vital for collaboration, tracking changes, and managing parallel workstreams.

- **Commit Messages:** Write clear, concise messages. The subject line must be in the imperative mood (e.g., 'Add feature...' not 'Added feature...').
- **Branching:** Use separate branches for features, bug fixes, and experiments. This isolates work and simplifies code review and integration.

#### Good Commit Message Example:
```
Add feature to calculate square of a number

Implement function to calculate square.
Add tests for the new function.
```

**Why it matters:** A clean Git history acts as a project diary, making it easy to understand the evolution of the codebase, pinpoint when bugs were introduced, and collaborate effectively.

## 📦 Dependencies

### Dependency Management

Ensures reproducible builds and consistent environments.

- **Use Virtual Environments:** Always isolate project dependencies using tools like 'venv' or 'conda'. This prevents conflicts between projects.
- **Use a Requirements File:** List all dependencies with their exact versions in a 'requirements.txt' file. Commit this file to version control.

#### Example 'requirements.txt':
```
requests==2.28.1
numpy==1.23.4
pandas==1.5.1
```

**Why it matters:** This eliminates the "it works on my machine" problem, streamlines developer onboarding, and makes deployments predictable and reliable.

## 🛡️ Security

### Security Best Practices

Security must be a primary consideration throughout development.

- **Input Validation:** Rigorously validate all user inputs (type, format, length, range). This is the first line of defense against attacks like SQL injection and XSS.
- **Avoid Hardcoding Secrets:** Never store API keys, passwords, or other credentials in source code. Use environment variables or a dedicated secrets management tool.

**Critical Importance:** These practices are non-negotiable. A single vulnerability can compromise the entire application and its data. Building securely from the start protects the project and its users.

## ⚡ Performance

### Application Performance

A data-driven approach to a fast and efficient user experience.

- **Optimize Hotspots:** Don't engage in premature optimization. Focus efforts on the parts of the code that are most critical to performance.
- **Use Profiling Tools:** Use profilers to get empirical data on performance bottlenecks.
  - For **Python**, use the built-in `cProfile` module.
  - For **JavaScript**, leverage browser developer tools (e.g., Chrome DevTools Performance tab).

  Don't guess where the code is slow—measure it.

**Guiding Principle:** "Premature optimization is the root of all evil." A targeted, evidence-based approach to performance yields the best results without adding unnecessary complexity to the codebase.

## ⚙️ Recommended Tools

### Python VSCode Extensions

- **Python:** Core language support, IntelliSense, debugging.
- **Ruff:** An extremely fast Python linter and formatter, replacing tools like Flake8 and Black. (Linter, Formatter)
- **Pytest IntelliSense & fixtures:** Enhanced support for writing tests. (Testing)
- **autoDocstring:** Automates the generation of docstrings. (Documentation)

### VSCode User Settings (Python & Ruff)

Recommended settings for Python and Ruff to enforce formatting and linting on save.

```json
"[python]": {
    "editor.formatOnType": true,
    "editor.formatOnSave": true,
    // "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.rulers": [
        79,
        99,
        129
    ],
    "editor.tabSize": 4,
    "editor.insertSpaces": true,
    "editor.autoIndent": "advanced",
    "editor.codeActionsOnSave": {
        // "source.organizeImports": "always",
        // "source.fixAll": "always"
        "source.organizeImports": "explicit",
        "source.fixAll": "explicit"
    },
    "editor.comments.insertSpace": true,
    "editor.renderWhitespace": "all",
},
"python.analysis.autoFormatStrings": true,
"ruff.lineLength": 99,
"ruff.exclude": [
    ".git",
    "__pycache__",
    ".vscode",
    ".mypy_cache",
    ".pytest_cache",
    ".tox",
    ".venv",
    ".vs-kubernetes"
],
"ruff.organizeImports": true,
"ruff.showSyntaxErrors": true,
"ruff.logLevel": "info",
```

### JavaScript (React/TS/JSX) VSCode Extensions

- **ESLint & Prettier - ESLint:** The essential linter and formatter combo. (Linter, Formatter)
- **Reactjs Code Snippets:** Accelerates React development. (Productivity)
- **Vitest / Vitest Runner / Vitest Snippets:** Support for a fast, modern test framework. (Testing)
- **Auto Import:** Automatically handles import statements. (Productivity)
- **Path Intellisense:** Autocompletion for file paths. (Productivity)

### General Productivity Extensions

- **Code Spell Checker:** Catches spelling errors in code and comments. (Documentation)
- **GitLens:** Supercharges Git capabilities within the editor. (Version Control)
- **Material Icon Theme:** Provides a pleasant visual experience for the file explorer. (UI/UX)
- **Github Copilot:** AI pair programmer for autocompletion and suggestions. (Productivity)
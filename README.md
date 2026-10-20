# Structured Output with TypedDict

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![Generative AI](https://img.shields.io/badge/Focus-Generative%20AI-purple)](https://ai.google.dev/)
[![Type Hints](https://img.shields.io/badge/Python-TypedDict-green)](https://docs.python.org/3/library/typing.html)

## 📌 Overview
 
This repository demonstrates the use of Python's `TypedDict` to define the expected structure of dictionary-based data.

In Generative AI applications, LLMs often produce information that needs to follow a predictable format. A defined schema can make that information easier to organize and use in Python applications.

`TypedDict` provides a lightweight way to describe dictionary keys and their expected value types using Python's type-hinting system.

## 🎯 Learning Objectives

- Understand the purpose of Python's `TypedDict`.
- Define dictionary structures with expected key and value types.
- Improve code readability using type hints.
- Understand how structured data representations relate to Generative AI workflows.
- Distinguish between type annotations and runtime data validation.

## 🛠️ Key Concepts

### 1. Typed Dictionary Definition

`TypedDict` lets you describe the expected structure of a dictionary by specifying its keys and value types.

For example:

```python
from typing import TypedDict

class Person(TypedDict):
    name: str
    age: int
```

This defines a dictionary structure with a `name` field expected to contain a string and an `age` field expected to contain an integer.

### 2. Type Hints and Data Structure

Type hints make the intended structure of data easier to understand and help supported IDEs and static type checkers identify potential type mismatches.

### 3. Important Limitation

`TypedDict` does **not** validate values at runtime by itself. For example, a dictionary containing `"35"` as a string for the `age` field may still be created, even though the type annotation specifies `int`.

If runtime validation is required, consider tools such as Pydantic.

## 🧰 Tech Stacks

- **Language:** Python
- **Core Concept:** `typing.TypedDict`
- **Application Area:** Structured data for Generative AI workflows

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or a compatible version
- A code editor or Python environment

### Run the Example

1. Clone the repository:

   ```bash
   git clone https://github.com/mani787060/structured_output_typeddict.git
   ```

2. Navigate to the project directory:

   ```bash
   cd structured_output_typeddict
   ```

3. Run the Python file:

   ```bash
   python app.py
   ```

   Replace `app.py` with your actual Python filename if it differs.

## 📚 Key Takeaway

`TypedDict` is useful for documenting the expected structure of dictionary data, but it is not a runtime validation system. Understanding this distinction is important when building reliable Python applications and working with structured outputs in Generative AI.

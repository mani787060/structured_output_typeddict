# Gemini Structured Output with TypedDict
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/Framework-LangChain-green)](https://www.langchain.com/)
[![Google AI](https://img.shields.io/badge/Model-Gemini%20Pro-4285F4)](https://ai.google.dev/)

## 🏗️ Project Overview
This repository demonstrates how to extract **Structured Data** from Google Gemini using Python's native `TypedDict`. While Pydantic is often used for heavy validation, `TypedDict` provides a more "Pythonic" and lightweight alternative. This project showcases how to force an LLM to return data in a predictable dictionary format, making it easy to integrate AI outputs directly into existing Python workflows.

---

## 🛠️ Key Technical Implementations

### 1. Schema-Driven Extraction
* **TypedDict Definition:** Defining fixed keys and value types (e.g., `str`, `int`, `list`) using standard Python typing.
* **Structural Constraints:** Using the schema to guide the LLM's response format, ensuring high-fidelity data extraction.

### 2. LangChain Orchestration
* **`with_structured_output`:** Utilizing the native LangChain interface to bind the TypedDict class directly to the Gemini Pro model.
* **Automatic Parsing:** Bypassing manual JSON parsing logic by letting the LangChain engine transform the raw response into a dictionary.

### 3. Flexible Data Modeling
* **Optional Keys:** Implementing `Required` and `NotRequired` (Python 3.11+) to handle missing or optional information in the source text.
* **Type Safety:** Improving developer experience with IDE autocompletion for extracted dictionary keys.

---

## 💻 Tech Stack
* **Language:** Python 3.9+
* **Orchestration:** LangChain (`langchain-core`, `langchain-google-genai`)
* **Core Logic:** Python `typing.TypedDict`
* **Model:** Google Gemini Pro
* **Environment:** `python-dotenv`


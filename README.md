# DocuMind-RAG
AI powered PDF question-answering assistant using RAG,FAISS,Ollama and Streamlit
# 🧠 DocuMind – AI-Powered PDF Assistant

## 📌 Overview

DocuMind is an AI-powered document question-answering application built using Retrieval-Augmented Generation (RAG). It enables users to upload PDF documents and interact with their content through natural language queries.

The application combines semantic search, vector embeddings and Large Language Models (LLMs) to generate context-aware answers based on uploaded documents.

## ✨ Features

- Multiple PDF document uploads
- Automated text extraction
- Document chunking and processing
- Semantic similarity search
- FAISS vector indexing
- Context-aware answer generation
- Retrieved source references
- Interactive Streamlit interface
- Local LLM execution
- No paid API key required

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | User interface |
| FAISS | Vector indexing and similarity search |
| Sentence Transformers | Text embeddings |
| Ollama | Local LLM execution |
| Llama 3.2 | Answer generation |
| PyPDF | PDF text extraction |

## 🏗️ System Architecture

```text
PDF Document Upload
        ↓
Text Extraction
        ↓
Document Chunking
        ↓
Embedding Generation
        ↓
FAISS Vector Index
        ↓
User Query
        ↓
Semantic Similarity Search
        ↓
Relevant Context Retrieval
        ↓
Llama 3.2
        ↓
Context-Aware Answer
```

## 📂 Project Structure

```text
DocuMind/
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Prerequisites

- Python 3.11
- Ollama
- Git (optional)
- VS Code (optional)

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the LLM

```bash
ollama pull llama3.

# Conversational RAG Assistant

## Project Overview

This project implements a Conversational RAG (Retrieval-Augmented Generation) Assistant with:

- Conversation Memory
- History-Aware Retrieval
- Tool Calling
- Routing Logic

The assistant can answer questions from retrieved documents and use external tools when needed.

---

## Features

### 1. Conversation Memory

Chat history is stored using LangChain message objects.

Example:

User: What is RAG?

User: Explain it more.

The assistant understands that "it" refers to RAG.

---

### 2. History-Aware Retrieval

Follow-up questions are rewritten into standalone questions before retrieval.

Example:

What are its benefits?

↓

What are the benefits of RAG?

---

### 3. RAG Pipeline

Workflow:

Document
→ Chunking
→ Embeddings
→ FAISS Vector Store
→ Retrieval
→ LLM Answer

---

### 4. Tool Calling

A calculator tool is implemented.

Example:

What is 25 * 18?

↓

Tool executes

↓

450

---

### 5. Routing Logic

If relevant context is found:

Question → RAG

Otherwise:

Question → Tool

---

## Technologies Used

- Python
- LangChain
- Ollama
- FAISS
- Sentence Transformers
- Jupyter Notebook

---

## Project Structure

```
conversational-rag-assistant/

├── Conversational_RAG_Assistant.ipynb
├── tools.py
├── README.md
├── requirements.txt
└── screenshots/
```

---

## How to Run

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Start Ollama

```bash
ollama run llama3.2
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run all notebook cells.

---

## Screenshots

See the screenshots folder for:

- Retrieval-based answer
- History-aware retrieval
- Tool calling example

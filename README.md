# TNPSC Group-I Indian Polity RAG Tutor

A domain-specific **Retrieval-Augmented Generation (RAG)** application that acts as an intelligent tutor for **TNPSC Group-I Mains – Indian Polity**.

The system answers questions **strictly from the official study material** using LangChain, FAISS vector store, HuggingFace embeddings, and a local LLM (Ollama). It is designed to provide accurate, exam-oriented, and context-grounded responses.

---

## Features

- Retrieval-Augmented Generation (RAG) pipeline
- Answers grounded only in the provided study material
- Uses FAISS for fast and efficient vector search
- High-quality embeddings with `BAAI/bge-base-en-v1.5`
- Local LLM support via Ollama (`phi4-mini`)
- Custom system prompt designed for TNPSC Group-I Mains style answers
- Structured and exam-oriented responses (Introduction → Body → Conclusion)
- Strict grounding — no hallucination from external knowledge

---

## Tech Stack

| Component              | Technology                          |
|------------------------|-------------------------------------|
| Framework              | LangChain                           |
| Vector Database        | FAISS                               |
| Embeddings             | HuggingFace (`BAAI/bge-base-en-v1.5`)|
| LLM                    | Ollama (`phi4-mini`)                |
| Document Loader        | Docx2txtLoader                      |
| Text Splitting         | RecursiveCharacterTextSplitter      |
| Language               | Python                              |

---

## How It Works

1. The official TNPSC Indian Polity study material (`.docx`) is loaded.
2. The document is split into overlapping chunks.
3. Chunks are converted into embeddings using HuggingFace.
4. Embeddings are stored in a FAISS vector index.
5. When a user asks a question:
   - Relevant chunks are retrieved from FAISS.
   - The retrieved context + question is passed to the LLM.
   - The LLM generates an answer **only** using the retrieved context.

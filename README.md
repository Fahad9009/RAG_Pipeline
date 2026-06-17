# RAG Pipeline using Groq + ChromaDB

This project is a Retrieval-Augmented Generation (RAG) pipeline built using Groq LLMs, ChromaDB, and HuggingFace embeddings.

The system retrieves relevant document chunks from a vector database and sends the retrieved context to the Groq LLM for accurate and context-aware response generation.

---

## Features

- Retrieval-Augmented Generation (RAG)
- Fast inference using Groq API
- Semantic search with embeddings
- ChromaDB vector storage
- Persistent vector database
- Context-aware question answering
- Easy integration with custom documents

---

## Tech Stack

- Python
- LangChain
- Groq API
- ChromaDB
- HuggingFace Embeddings
- Sentence Transformers

---

## Embedding Model

This project uses the following embedding model:

`sentence-transformers/all-MiniLM-L6-v2`

---

## Project Structure

```bash
project/
├── main.py                # Main RAG pipeline
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/ciphermosaic/RAG_Pipeline.git
cd RAG_Pipeline
```

Install dependencies:

```bash
pip install -r requirements.txt
```


## Workflow

1. Load documents
2. Split documents into chunks
3. Generate embeddings
4. Store embeddings in ChromaDB
5. Retrieve relevant chunks
6. Send retrieved context to Groq LLM
7. Generate final response

---

## Running the Project

```bash
python main.py
```

---

## Example Use Cases

- AI Chat with PDFs
- Knowledge Base Assistant
- Semantic Search
- Context-Aware QA System
- Document Intelligence

---

## Future Improvements

- Streamlit frontend
- Multi-document support
- Chat history memory
- Hybrid retrieval
- Metadata filtering
- API deployment

---

## License

MIT License

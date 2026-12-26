# DocuMind AI 🧠

> REST API for asking questions about PDF documents, using Retrieval Augmented Generation (RAG)

## What It Does
Upload a PDF and ask questions about it. DocuMind AI finds the most
relevant parts of the document and passes them to an LLM, which is
instructed to answer only from those parts. Each response includes the
source excerpts and a retrieval score.

## Tech Stack
Python • FastAPI • ChromaDB • Sentence Transformers • Groq API
SQLAlchemy • SQLite • JWT Authentication • PyMuPDF

The RAG pipeline is written directly against the ChromaDB and Groq
clients, without a framework. See `rag_pipeline.py`.

## Architecture
```
PDF upload → PyMuPDF text extraction
→ Fixed-size chunking (800 characters, 100 overlap)
→ Sentence Transformers embeddings (all-MiniLM-L6-v2, 384-dim, local)
→ ChromaDB storage (one collection per document)
→ Question embedding → Cosine similarity retrieval (top 4)
→ Answer generation with an LLM on Groq
→ Answer + source excerpts + retrieval score
```

## Features
- JWT authentication with bcrypt password hashing
- Per-user access control on documents and chat history
- PDF processing in a background task, with a status for each document
- Prompt that limits answers to the retrieved excerpts, and says so when the answer isn't there
- Retrieval score (average cosine similarity) returned with every answer
- Retries on failed LLM calls, a global exception handler and request logging

## Quick Start
Tested with Python 3.11 and 3.12. You need a [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/Anand-1216/documind-ai
cd documind-ai
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Windows: copy .env.example .env
```

Open `.env` and set `SECRET_KEY` and `GROQ_API_KEY`, then start the server:

```bash
uvicorn main:app --reload
```

The first start downloads the embedding model. When the server is running,
open http://127.0.0.1:8000/docs to try the API:

1. Create an account with `POST /users/register`
2. Get a token from `POST /users/login`, click **Authorize** and paste it
3. Upload a PDF with `POST /documents/upload`
4. Check `GET /documents/{document_id}` until the status is `ready`
5. Ask a question with `POST /chat/{document_id}`

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /users/register | Create account |
| POST | /users/login | Get JWT token |
| POST | /documents/upload | Upload PDF |
| GET | /documents/ | List documents |
| GET | /documents/{document_id} | Document status |
| DELETE | /documents/{document_id} | Delete document, embeddings and chat history |
| POST | /chat/{document_id} | Ask question |
| GET | /chat/{document_id}/history | Chat history |
| DELETE | /chat/{chat_id} | Delete chat entry |
| GET | /health | Health check |

## Limitations
- Only PDFs with selectable text work. Scanned PDFs need OCR, which isn't included.
- PDFs are limited to 10 MB by default (`MAX_FILE_SIZE_MB`).
- SQLite and local file storage, so it is meant to run on a single machine.

## What I Learned Building This
- RAG pipeline from scratch: chunking, embedding, retrieval
- Vector databases: ChromaDB with cosine similarity search
- JWT authentication in FastAPI
- Background task processing, logging and error handling

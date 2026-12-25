<div align="center">

# Cognivault

**Upload a PDF, ask a question in plain English, and get an answer based on what the document says.**

[How it works](#rag-pipeline) &nbsp;·&nbsp; [Run it locally](#installation--running-locally) &nbsp;·&nbsp; [Design notes](docs/DESIGN_NOTES.md)

![React](https://img.shields.io/badge/React-20232a?logo=react) ![Express](https://img.shields.io/badge/Express-000?logo=express) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![pgvector](https://img.shields.io/badge/PostgreSQL_+_pgvector-336791?logo=postgresql&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4285f4?logo=googlegemini&logoColor=white)

<img src="docs/images/chat.png" width="900" alt="Cognivault chat screen with a PDF upload panel" />

</div>

Finding one answer in a long report by hand is slow, and sending the whole report to an AI model is costly. Cognivault splits each PDF into small pieces, finds the three that best match your question, and gives only those to the model.

Before searching, it also decides **whether** it needs to: a document question goes to search, an employee lookup goes to a function, and a greeting is simply answered.

---

## Problem Statement

Project information is often scattered across PDF reports, specifications, and policies. Relying on manual search is inefficient. Conversely, providing an entire 500-page document to a Large Language Model is expensive and often exceeds context limits. RAG provides a way to retrieve relevant content before generation, ensuring the LLM only operates on relevant context.

---

## Solution

Cognivault addresses this through a modular pipeline:

### Document Ingestion
`Document` → `Text Extraction (PyPDF2)` → `Fixed-Size Chunking` → `Embedding (Google GenAI)` → `Vector Storage (pgvector)`

### Query Answering
`Question` → `LLM Router` → `Query Embedding` → `Vector Search` → `Top-3 Relevant Chunks` → `Prompt Construction` → `Gemini LLM` → `Answer`

---

## Project Status

| Area | Status |
|------|--------|
| Backend API (Node.js) | ✅ Implemented |
| Frontend UI (React + Vite) | ✅ Implemented |
| Document Ingestion (PDF) | ✅ Implemented |
| Chunking (Fixed-Size) | ✅ Implemented |
| Embeddings (`text-embedding-004`) | ✅ Implemented |
| Vector Database (`pgvector`) | ✅ Implemented |
| RAG Retrieval Pipeline | ✅ Implemented |
| LLM Integration (`gemini-2.5-flash`) | ✅ Implemented |
| LLM-Based Query Router | ✅ Implemented |
| Conversation Memory | ✅ Implemented |
| Basic Input Guardrails | ✅ Implemented |
| Docker Containerization | ✅ Implemented |
| Automated Evaluation Script | ✅ Implemented |
| Pytest Unit Testing | ✅ Implemented |
| Source Citations | 🔄 In Progress |
| Redis Caching | ⏳ Planned |
| Response Streaming | ⏳ Planned |

---

## Key Features

| Feature | Description | Status |
|---------|-------------|--------|
| **Vector Search** | Retrieves document chunks based on cosine similarity using `pgvector`. | ✅ Implemented |
| **LLM-Based Query Router** | Uses Gemini to classify user intent, routing queries to RAG search, internal Tool execution, or general chat. | ✅ Implemented |
| **Input Guardrails** | A Node.js middleware checks input arrays against known prompt-injection patterns before forwarding to the AI service. | ✅ Implemented |
| **Automated Evaluation** | An included script uses the LLM to inspect generated responses for relevance and faithfulness. | ✅ Implemented |
| **Containerization** | The application services and database are configured to run via a single `docker-compose.yml`. | ✅ Implemented |

---

## Technology Stack

| Layer | Technology | Responsibility |
|-------|------------|----------------|
| **Frontend** | React + Vite + Tailwind 4 | User interface |
| **Application Backend** | Node.js + Express | API Gateway, input validation, guardrails |
| **AI Service** | Python + FastAPI | AI processing, orchestration, and embeddings |
| **Database** | PostgreSQL | Structured application data |
| **Vector Search** | pgvector | Semantic retrieval via cosine similarity |
| **AI Provider** | Google GenAI SDK | Embeddings (`text-embedding-004`) + LLM (`gemini-2.5-flash`) |
| **Containerization** | Docker | Local reproducible environment |
| **Testing** | pytest | Python service unit testing |

---

## Why This Tech Stack?

### Node.js + Express
Used for the application API and communication between the frontend and Python AI service. Node.js provides an asynchronous application layer suitable for handling API and I/O operations (like proxying file uploads via `multer`).

### Python + FastAPI
Used for AI-specific processing because the Python ecosystem provides direct access to document-processing libraries (`PyPDF2`) and native GenAI SDKs. FastAPI handles data validation via Pydantic.

### PostgreSQL + pgvector
Used to keep structured application data and vector embeddings within the same database system. `pgvector` allows vector similarity search to be performed within PostgreSQL, reducing the need for a separate vector database for the current project. A dedicated vector database may be considered if retrieval requirements or dataset size grow significantly.

### Docker
Used to provide consistent local environments for the application services and dependencies, ensuring PostgreSQL and the microservices spin up predictably.

---

## System Architecture

```mermaid
flowchart LR
    User[User]
    Frontend[React Frontend]
    Backend[Node.js + Express]
    AI[Python + FastAPI]
    DB[(PostgreSQL + pgvector)]
    LLM[Google Gemini]

    User --> Frontend
    Frontend --> Backend
    Backend --> AI
    Backend --> DB
    AI --> DB
    AI --> LLM
    AI --> Backend
    Backend --> Frontend
```

---

## RAG Pipeline

### What is RAG?
Retrieval-Augmented Generation (RAG) combines information retrieval with language generation.

### Cognivault RAG Flow
1. **Query**: User asks a question.
2. **Embedding**: The text is converted into a 768-dimensional vector using `text-embedding-004`.
3. **Vector Search**: The system performs a cosine similarity search against `pgvector` to find the nearest vectors.
4. **Top-K Chunks**: The top 3 closest chunks are retrieved.
5. **Prompt**: The chunks and conversation history are combined into a prompt.
6. **LLM**: `gemini-2.5-flash` generates a response grounded in the provided context.

---

## Agentic Routing

An LLM-based query router evaluates the incoming user message to classify intent. It determines whether to:
- Use **RAG** to search the document database.
- Use a **Tool** (e.g., executing a local Python function to retrieve employee details).
- Answer **Generally** without external context.

This is a controlled workflow designed to bypass unnecessary vector searches when a user is merely greeting the system or asking for a specific programmatic lookup.

---

## Document Ingestion

When a PDF is uploaded, `PyPDF2` extracts the text. The text is split using **fixed-size chunking** (500 characters with a 50-character overlap). Overlap ensures that sentences at chunk boundaries retain their semantic context. The chunks are then embedded and saved to PostgreSQL.

---

## Environment Variables

Copy `.env.example` to `.env` and fill in the values.

```env
# Application Layer
PORT=3000
AI_SERVICE_URL=http://ai-service:8000

# AI Layer
LLM_API_KEY=your_google_gemini_api_key_here
DATABASE_URL=postgresql://user:password@db:5432/cognivault
```

---

## Installation & Running Locally

The easiest way to run the platform is via Docker.

1. Clone the repository:
   ```bash
   git clone https://github.com/nitin-code6/cognivault.git
   cd cognivault
   ```
2. Create and configure your `.env` file.
3. Start the database and turn on its vector extension. This is needed only the first time:
   ```bash
   docker-compose up -d db
   docker-compose exec db psql -U user -d cognivault -c "CREATE EXTENSION IF NOT EXISTS vector;"
   ```
   If the second command says the database is still starting, wait a few seconds and run it again.
4. Start everything:
   ```bash
   docker-compose up --build
   ```
5. Open the app at `http://localhost:5173`.

---

## API Documentation

### Node.js Gateway

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Gateway health check |
| POST | `/api/chat` | Receives chat messages, performs guardrail checks, proxies to AI Service |
| POST | `/api/documents/upload` | Receives multipart form data, proxies file to AI service |

### AI Service (Python)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | AI Service health check |
| POST | `/api/chat` | Accepts `{ message, filter_filename, history }`. Routes query and returns response. |
| POST | `/api/documents/upload` | Accepts PDF file, chunks text, embeds, and stores in DB. |

---

## Limitations

- Supported document formats are currently limited to PDF.
- Retrieval quality heavily depends on fixed-size chunking boundaries; semantic boundary detection is not yet implemented.
- LLM responses remain probabilistic; users must verify critical information.
- The prompt injection middleware relies on strict string matching ("ignore all previous instructions") and is not a comprehensive security solution.
- Redis caching and response streaming are planned but not yet active.

---

## Author

**Nitin Kumar** · [GitHub](https://github.com/nitin-code6) · [LinkedIn](https://linkedin.com/in/nitbit07) · [Email](mailto:nitbit710@gmail.com)

Released under the [MIT License](LICENSE).

# RAG Application - Retrieval Augmented Generation System

A full-stack web application that implements Retrieval Augmented Generation (RAG). Upload documents, store them as vector embeddings, and ask questions that are answered using retrieval plus LLM generation.

## Table of Contents

- [Introduction](#introduction)
- [Description](#description)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Advantages](#advantages)
- [Disadvantages](#disadvantages)
- [Limitations](#limitations)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Database](#database)
- [Authentication](#authentication)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## Introduction

The RAG Application combines modern Large Language Models (LLMs) with document retrieval to provide accurate, context-aware answers grounded in your own documents. It bridges the gap between static document repositories and conversational AI.

## Description

### What is RAG?

Retrieval Augmented Generation combines three steps:

1. **Retrieval**: Finding relevant passages from a knowledge base
2. **Augmentation**: Enriching the query with the retrieved context
3. **Generation**: Using an LLM to produce an answer from the augmented context

### Application Overview

- **Document Management**: Upload and manage PDF, TXT, CSV, DOCX and XLSX files
- **Vector Storage**: Automatic conversion of documents into embeddings for semantic search
- **Chat Interface**: Conversational UI with chat history
- **Multi-LLM Support**: Google Gemini and Hugging Face models
- **User Authentication**: JWT-based authentication and authorization
- **Admin Panel**: Tools for managing users and documents
- **Session Management**: Persistent chat sessions

### Key Components

- **Backend**: FastAPI REST API
- **Frontend**: React with Material-UI
- **Vector Database**: ChromaDB
- **Relational Database**: SQLite (users, chat history, metadata)
- **Document Processing**: Automatic parsing and chunking

## Features

**Authentication & Authorization**
- JWT-based authentication
- Role-based access control (Admin, User)
- Token blacklisting for logout

**Document Management**
- Multi-format upload (PDF, TXT, CSV, DOCX, XLSX)
- Automatic chunking and embedding
- Document metadata tracking
- File size validation (up to 10MB)

**Chat & Conversation**
- Context-aware responses using RAG
- Chat history and session management
- Conversation persistence

**Vector Search**
- Semantic similarity search
- Multi-embedding model support
- Configurable retrieval (top-k)

**Multiple LLM Providers**
- Google Gemini
- Hugging Face
- Configurable model parameters

**Admin Features**
- User management
- Document management
- System configuration
- Evaluation reports

**API Documentation**
- Auto-generated OpenAPI/Swagger docs
- RESTful design with validation and error handling

## Tech Stack

### Backend
- **Framework**: FastAPI
- **Database**: SQLite with SQLAlchemy ORM
- **Migrations**: Alembic
- **Vector Store**: ChromaDB
- **Authentication**: PyJWT
- **LLM Integration**: LangChain, Google GenAI, Hugging Face Inference
- **Document Processing**: docx2txt, openpyxl, PDF parsing libraries
- **Server**: Uvicorn

### Frontend
- **Framework**: React 19 with Vite
- **Routing**: React Router v7
- **UI Library**: Material-UI (MUI) v9
- **HTTP Client**: Axios
- **Styling**: Tailwind CSS, Emotion

### Tools
- pip (Python), npm (Node.js), Git
- Python 3.10+, Node.js 16+

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       React Frontend                        │
│                    (Vite + Material-UI)                     │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP/REST
┌────────────────────────▼────────────────────────────────────┐
│                      FastAPI Backend                        │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Auth Layer  │  │  API Routes  │  │   Services   │       │
│  │    (JWT)     │  │   (V1 API)   │  │   Business   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│                          │                                  │
│  ┌──────────────┐  ┌─────▼───────┐  ┌──────────────┐        │
│  │ Repositories │  │   Models    │  │   Schemas    │        │
│  │ (Data Access)│  │   (ORM)     │  │  (Pydantic)  │        │
│  └──────────────┘  └─────────────┘  └──────────────┘        │
└────────────────────┬────────────────────┬───────────────────┘
                     │                    │
          ┌──────────▼──────────┐  ┌──────▼────────────┐
          │   SQLite Database   │  │     ChromaDB      │
          │  (User, Chat,       │  │   (Embeddings,    │
          │   Documents)        │  │   Vector Search)  │
          └─────────────────────┘  └───────────────────┘
```

## Advantages

**For Users**
- Responses grounded in document content, reducing hallucinations
- Fast semantic search across large document collections
- Intuitive chat-based interface
- Multi-format document support

**For Developers**
- Modular, layered architecture
- Pydantic schemas and type hints throughout
- Flexible LLM provider support
- Automatic Swagger/OpenAPI docs
- Alembic for schema version control

**For Organizations**
- Makes existing documents searchable and conversational
- Centralized knowledge management
- Extensible with new providers and document types

## Disadvantages

**Technical**
- Added latency from retrieval, augmentation and generation steps
- Long documents can exceed LLM context windows
- Retrieval quality depends on embedding quality
- Larger collections increase storage and search time
- Single-node deployment

**Operational**
- LLMs can still produce plausible but incorrect answers
- Multiple services to monitor (API, SQLite, ChromaDB)
- Slower first queries due to model loading
- Subject to external LLM provider rate limits and cost

**Integration**
- Large embedding models need significant memory
- Requires downloading pre-trained models
- Depends on Google Gemini / Hugging Face availability
- Complex PDFs with images or tables may parse poorly

## Limitations

**Knowledge & Content**
- Answers are limited to uploaded documents
- No real-time information
- Primarily optimized for English
- Document changes require re-upload and re-embedding

**System**
- Maximum 10MB per file
- Supported formats: PDF, TXT, CSV, DOCX, XLSX
- Default response limit of 512 tokens
- Performance degrades under many concurrent users
- Storage limited by local disk

**Security & Access**
- No end-to-end encryption
- Single-factor authentication (no 2FA)
- API rate limiting not fully implemented
- Limited audit logging

**Scalability**
- No horizontal scaling or load balancing
- SQLite is unsuitable for high concurrency
- No caching layer
- Memory-intensive embedding models

## Installation

### Prerequisites

- Python 3.10 or higher
- Node.js 16 or higher
- npm 8 or higher
- Git

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd rag
```

### Step 2: Backend Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the `backend` directory:

```env
# App Configuration
APP_NAME=RAG Application Backend
APP_VERSION=1.0.0
ENVIRONMENT=development

# Database
DATABASE_URL=sqlite:///./rag_app.db

# JWT Configuration
JWT_SECRET_KEY=your-secret-key-change-this-in-production
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Google Gemini API (optional)
GOOGLE_API_KEY=your-google-api-key

# Upload Configuration
UPLOAD_DIR=uploads
CHROMA_DB_DIR=chroma_db
ALLOWED_FILE_TYPES=.pdf,.txt,.csv,.docx,.xlsx
MAX_FILE_SIZE_MB=10

# CORS Configuration
CORS_ORIGINS=http://localhost:5173,http://localhost:3000

# Embedding Configuration
EMBEDDING_PROVIDER=huggingface
HF_EMBEDDING_MODEL=BAAI/bge-m3
HF_EMBEDDING_PROVIDER=auto
HF_TOKEN=your-huggingface-token

# LLM Configuration
LLM_PROVIDER=huggingface
GEMINI_LLM_MODEL=gemini-1.5-flash-8b
HF_LLM_MODEL=meta-llama/Llama-3.1-8B-Instruct
HF_INFERENCE_PROVIDER=novita

# LLM Parameters
LLM_MAX_TOKENS=512
LLM_TEMPERATURE=0.2

# RAG Configuration
RAG_TOP_K=4
MAX_HISTORY_MESSAGES=6
MAX_DOCUMENT_CONTEXT_CHARS=5000
MAX_HISTORY_CONTEXT_CHARS=2000
MAX_QUESTION_CHARS=1000
```

> Never commit your `.env` file or real API keys. Make sure `.env` is listed in `.gitignore`.

### Step 3: Frontend Setup

```bash
cd ../frontend
npm install
```

### Step 4: Initialize the Database

```bash
cd ../backend
alembic revision --autogenerate -m "Initial schema"
alembic upgrade head
```

## Configuration

All backend configuration is managed through environment variables (see the `.env` example above).

| Variable | Description | Default |
|----------|-------------|---------|
| `EMBEDDING_PROVIDER` | Provider for embeddings (`huggingface`, `openai`) | `huggingface` |
| `LLM_PROVIDER` | Provider for the LLM (`huggingface`, `gemini`) | `huggingface` |
| `RAG_TOP_K` | Number of chunks to retrieve | `4` |
| `MAX_FILE_SIZE_MB` | Maximum upload file size | `10` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT token expiration | `30` |

Frontend configuration lives in `vite.config.js`, `tailwind.config.js` and optional `.env` files.

## Running the Application

### Backend

```bash
cd backend
source venv/bin/activate
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

- API: http://localhost:8000
- Docs: http://localhost:8000/docs

### Frontend

```bash
cd frontend
npm run dev
```

- App: http://localhost:5173

### Production Build

```bash
cd frontend
npm run build
```

Output is written to `dist/`.

## Project Structure

```
rag/
├── backend/
│   ├── app/
│   │   ├── api/               # API routes
│   │   ├── core/              # Core configuration and utilities
│   │   ├── db/                # Database configuration
│   │   ├── models/            # SQLAlchemy ORM models
│   │   ├── repositories/      # Data access layer
│   │   ├── schemas/           # Pydantic request/response schemas
│   │   ├── services/          # Business logic
│   │   ├── utils/             # Utility functions
│   │   └── main.py            # Application entry point
│   ├── alembic/               # Database migrations
│   ├── evaluation/            # RAG evaluation scripts and reports
│   ├── chroma_db/             # ChromaDB storage
│   ├── uploads/               # Uploaded files
│   ├── requirements.txt
│   └── alembic.ini
│
├── frontend/
│   ├── src/
│   │   ├── api/               # API client setup
│   │   ├── auth/              # Authentication logic
│   │   ├── components/        # React components
│   │   ├── context/           # Context providers
│   │   ├── hooks/             # Custom hooks
│   │   ├── layouts/           # Layout components
│   │   ├── pages/             # Page components
│   │   ├── routes/            # Route configuration
│   │   ├── theme/             # Theme configuration
│   │   ├── utils/             # Utility functions
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
└── README.md
```

## API Documentation

Interactive docs are available at `http://localhost:8000/docs` once the backend is running.

### Authentication
- `POST /api/v1/auth/register` - Register a new user
- `POST /api/v1/auth/login` - Log in
- `POST /api/v1/auth/refresh` - Refresh access token
- `POST /api/v1/auth/logout` - Log out

### Documents
- `GET /api/v1/documents/` - List documents
- `POST /api/v1/documents/upload` - Upload a document
- `DELETE /api/v1/documents/{id}` - Delete a document

### Chat
- `GET /api/v1/chat/sessions` - List chat sessions
- `POST /api/v1/chat/sessions` - Create a chat session
- `POST /api/v1/chat/message` - Send a message and get a RAG response
- `GET /api/v1/chat/history/{session_id}` - Get chat history

### Admin (requires Admin role)
- `GET /api/v1/admin/users` - List all users
- `PUT /api/v1/admin/users/{id}` - Update a user
- `DELETE /api/v1/admin/users/{id}` - Delete a user

## Database

### Schema

SQLite with these main tables:

- `users` - User accounts and credentials
- `chat_sessions` - Conversation sessions
- `chat_messages` - Messages within sessions
- `documents` - Uploaded document metadata
- `token_blacklist` - Invalidated JWT tokens

### Migrations

Fresh setup:

```bash
cd backend
alembic revision --autogenerate -m "Initial schema"
alembic upgrade head
```

After model changes:

```bash
alembic revision --autogenerate -m "Description of changes"
# Review the generated file in backend/alembic/versions/
alembic upgrade head
```

Rollback:

```bash
alembic downgrade -1
# or
alembic downgrade <revision_id>
```

### Storage Locations

- SQLite: `backend/rag_app.db`
- ChromaDB: `backend/chroma_db/`

## Authentication

1. The user logs in with credentials.
2. The server returns an `access_token` and a `refresh_token`.
3. The client sends the access token in the `Authorization: Bearer <token>` header.
4. Expired tokens are renewed with the refresh token.

All endpoints except `/auth/login` and `/auth/register` require authentication:

```bash
curl -H "Authorization: Bearer <your-token>" http://localhost:8000/api/v1/documents/
```

## Testing

Run the evaluation scripts:

```bash
cd backend/evaluation
python run_ragas_gemini_eval.py
python run_ragas_llama_hf_eval.py
python run_free_eval.py
```

## Troubleshooting

**"Module not found" errors**
- Activate the virtual environment: `source venv/bin/activate`

**Port already in use (8000 or 5173)**
- Use a different port: `--port 8001` (backend) or `--port 5174` (frontend)

**ChromaDB errors**
- Delete the vector store and restart: `rm -rf backend/chroma_db/`

**Database locked error**
- Close all connections and remove the DB file: `rm backend/rag_app.db`

**"No such revision" or "Can't locate revision identified by" with Alembic**
- Check that migration files exist: `ls backend/alembic/versions/`
- If none exist, create the initial migration:
  ```bash
  cd backend
  alembic revision --autogenerate -m "Initial schema"
  alembic upgrade head
  ```

## Future Enhancements

- [ ] PostgreSQL for production scalability
- [ ] Redis caching layer
- [ ] Rate limiting and API quotas
- [ ] Two-factor authentication (2FA)
- [ ] More document formats (PPT, web links)
- [ ] Real-time collaborative chat
- [ ] Advanced analytics and usage tracking
- [ ] Multi-language support
- [ ] Horizontal scaling with Docker/Kubernetes

## Contributing

1. Create a branch: `git checkout -b feature/your-feature`
2. Make your changes
3. Run tests and linting
4. Commit with a meaningful message: `git commit -m "Add: feature description"`
5. Push: `git push origin feature/your-feature`
6. Open a Pull Request

**Code style**
- Python: follow PEP 8
- JavaScript/React: use the provided ESLint configuration
- Commits: conventional commit format
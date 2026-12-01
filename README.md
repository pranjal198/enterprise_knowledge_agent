# Enterprise Knowledge Assistant

Enterprise Knowledge Assistant — Full-Stack Agentic RAG Platform built with Python, FastAPI, React, Vite, LangChain, Google Gemini, ChromaDB, and PostgreSQL.

## Features

- **PDF Document Ingestion & RAG Q&A**: Efficient ingestion of PDF documents with semantic vector search powered by Gemini Embeddings and ChromaDB.
- **Agentic Tool-Calling Workflow**: Intelligent routing via LangChain and Google Gemini dynamically executing across Document Search, Tavily Web Search, and Calculator tools.
- **Persistent Conversational Memory**: Full message history tracking and conversational context across multi-turn user interactions.
- **Production Security**: Robust JWT authentication and authorization safeguarding document uploads and user resources.
- **PostgreSQL & Async Background Tasks**: Reliable PostgreSQL persistence using SQLAlchemy ORM alongside asynchronous background task processing for document ingestion.
- **Automated Testing**: Comprehensive Pytest test suite ensuring reliable backend functionality and API stability.

## Tech Stack

- **Frontend**: React, JavaScript, Vite
- **Backend & Security**: Python, FastAPI, JWT Authentication, Asynchronous Background Processing, SQLAlchemy, PostgreSQL
- **AI & Vector Search**: Google Gemini, LangChain, Gemini Embeddings, ChromaDB, Tavily Web Search
- **Testing**: Pytest

## Project Structure

```
enterprise_knowledge_agent/
├── backend/
│   ├── app/
│   │   ├── agent/         # LangChain agent workflow & tool definitions
│   │   ├── api/           # FastAPI routers and endpoints
│   │   ├── auth/          # JWT authentication & security dependencies
│   │   ├── core/          # App models and core configurations
│   │   ├── database/      # SQLAlchemy DB models and session management
│   │   ├── generation/    # Gemini LLM response generation logic
│   │   ├── ingestion/     # PDF loading, text chunking, and embedding
│   │   ├── retrieval/     # ChromaDB vector store integration & search
│   │   ├── tasks/         # Async background task handlers
│   │   └── main.py        # FastAPI application entry point
│   ├── alembic/           # Database migration scripts
│   ├── tests/             # Automated test suite (pytest)
│   └── requirements.txt   # Python dependencies
├── data/
│   └── documents/         # Stored document files
├── frontend/              # React + Vite UI application
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL database instance

### Environment Setup

Create a `.env` file inside the `backend` directory with the following environment variables:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
TAVILY_API_KEY=your_tavily_api_key
DATABASE_URL=postgresql://user:password@localhost:5432/enterprise_knowledge_db
JWT_SECRET=your_jwt_secret_key
```

### Installation & Setup

1. **Clone the Repository**

   ```bash
   git clone https://github.com/pranjal198/enterprise_knowledge_agent.git
   cd enterprise_knowledge_agent
   ```

2. **Backend Setup**

   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload
   ```

3. **Frontend Setup**

   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```

### Running Tests

Execute the automated test suite using Pytest:

```bash
cd backend
pytest
```

## Future Improvements

- **Hybrid Search & Reranking**: Combining dense vector embeddings with BM25 keyword search and cross-encoder reranking.
- **Streaming Responses**: Real-time token streaming using Server-Sent Events (SSE) or WebSockets.
- **RAG Evaluation**: Continuous quality evaluation using frameworks like Ragas or OpenAI Evals.
- **Docker Containerization**: Full Docker containerization with docker-compose for single-command orchestration.

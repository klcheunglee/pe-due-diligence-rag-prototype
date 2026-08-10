# PE Due-Diligence RAG Assistant

A portfolio project that demonstrates Python, FastAPI, RAG, embeddings, Azure OpenAI,
testing, Docker and CI in a private-equity research use case.

All sample documents are synthetic.

## What it does

The API indexes fictional diligence notes, creates embeddings, retrieves the most relevant
evidence for a question, and uses an Azure OpenAI chat model to produce a grounded answer
with source references.

Example:

> What are the main risks that an investment committee should investigate for Alpha Manufacturing?

## Architecture

```text
Markdown documents
  -> text chunking
  -> Azure OpenAI embeddings
  -> cosine-similarity retrieval
  -> top-k evidence
  -> Azure OpenAI chat model
  -> grounded answer + citations
  -> FastAPI JSON response
```

The retrieval layer is framework-free on purpose so the RAG mechanics remain visible.
A later extension can use PostgreSQL/pgvector, Azure AI Search, LangGraph, or Microsoft
Agent Framework.

## Skills demonstrated

- Python
- FastAPI and REST APIs
- Azure OpenAI chat and embeddings
- Retrieval-augmented generation
- Prompt grounding and source citation
- Data preparation and chunking
- Vector similarity
- Docker
- Pytest
- GitHub Actions CI
- Secrets through environment variables

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

On Windows, activate with:

```powershell
.venv\Scripts\activate
```

Add your Azure OpenAI endpoint, key and deployment names to `.env`.

Open:

```text
http://localhost:8000/docs
```

Index the documents:

```bash
curl -X POST http://localhost:8000/index
```

Ask a question:

```bash
curl -X POST http://localhost:8000/ask   -H "Content-Type: application/json"   -d '{"question":"What are the most important diligence risks for Alpha Manufacturing?"}'
```

## Docker

```bash
docker build -t pe-rag-assistant .
docker run --env-file .env -p 8000:8000 pe-rag-assistant
```

## Tests

```bash
pytest -q
```

GitHub Actions runs the tests after each push and pull request.

## CV-ready description

**Private Equity Due-Diligence RAG Assistant | Python, FastAPI, Azure OpenAI, Docker**

- Built a retrieval-augmented generation API that answers due-diligence questions from
  investment documents and returns traceable source evidence.
- Implemented document chunking, Azure OpenAI embeddings, cosine-similarity retrieval and
  grounded LLM responses in Python.
- Exposed the workflow through FastAPI, containerised the service with Docker, and added
  automated tests and GitHub Actions CI.
- Designed the project around private-equity research use cases, with synthetic data to
  avoid confidentiality risks.

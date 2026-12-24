# AarogyaMitra

AarogyaMitra is a health chatbot backend built with FastAPI and Rasa. It checks user messages for emergency words and risky intents, finds a health intent with Rasa, scores how safe the reply is (HRRS), and generates an answer using Groq (OpenAI-compatible API).

## What is in this repo

- `backend/` - FastAPI server, auth (JWT + roles), safety rules, HRRS scoring, learning and analytics modules, SQLite database models, and tests.
- `channel_adaptor/` - Adapters for WhatsApp and SMS messages (`webhook.py`, `formatter.py`, `sender.py`, and shared `CommonMessage` format).
- `rasa/` - Rasa NLU training data, domain file, rules, stories, and custom actions (supports English, Hindi, and Hinglish).
- `rag/` - Helpers for text cleaning, chunking, embeddings, prompt template, and a mock retrieval module.
- `knowledge_graph/` - Graph schema notes and a sample Cypher seed file for Dengue.
- `evaluation/` - Script, test questions, and saved results for checking Rasa intent and entity accuracy.
- `scripts/simulator.py` - Simple terminal script to send test chat messages to the backend.
- `docker-compose.yml` - Runs the backend and Rasa together using Docker.

## Main API endpoints

- `POST /api/v1/chat/message` - Sends a user message through the chat pipeline and returns an answer, intent, action, HRRS score, and sources.
- `POST /api/v1/auth/login` - Logs in a user (OAuth2 form fields: `username`, `password`) and returns a JWT token.
- `GET /api/v1/auth/dashboard/asha` - Protected test route for users with the `ASHA` role.
- `GET /api/v1/analytics/trends` - Protected route (`ASHA` role) returning sample symptom trend data.
- `POST /webhook/whatsapp` - Receives a WhatsApp webhook payload, runs it through the chat pipeline, and returns a reply.

Note: `channel_adaptor/sms/webhook.py` also defines `POST /webhook/sms`, but it is not mounted in `backend/app/main.py` yet.

## Environment variables

Create a `.env` file in `backend/` (or pass these in Docker):

- `SECRET_KEY` - Secret key for signing JWT tokens. Always set this before deploying. If missing, the code falls back to a default key meant only for local testing.
- `GROQ_API_KEY` - API key for Groq LLM answers. If missing, the backend returns a fallback message with the retrieved context instead of calling the LLM.
- `RASA_URL` - Base URL of the Rasa server. Defaults to `http://localhost:5005`. Set to `http://rasa:5005` in Docker Compose.
- `EMBEDDING_MODEL_NAME` - Optional model name used by `rag/embeddings/embedder.py`. Defaults to `sentence-transformers/all-MiniLM-L6-v2`.

## How to run locally

1. Install backend packages:

   ```bash
   cd backend
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. Start the backend server (from inside `backend/`):

   ```bash
   uvicorn app.main:app --reload --port 8000
   ```

   API docs will be at `http://localhost:8000/docs`.

3. Optional: run the local chat simulator in another terminal:

   ```bash
   python3 scripts/simulator.py
   ```

4. Optional: run Rasa evaluation (requires Rasa running on port 5005):

   ```bash
   python3 evaluation/scripts/evaluation_rasa.py
   ```

## How to run with Docker

From the repo root:

```bash
docker compose up --build
```

This starts:
- Backend on `http://localhost:8000`
- Rasa on `http://localhost:5005`

To enable LLM replies, add `GROQ_API_KEY` and `SECRET_KEY` to the `backend` service environment in `docker-compose.yml` or load them from a `.env` file.

## How to run tests

From inside `backend/` (with the virtual env active and `pytest` installed):

```bash
pytest
```

Tests currently cover:
- Safety checks (`backend/tests/safety/`)
- HRRS scoring (`backend/tests/hrrs/`)
- Learning retention and teach-back (`backend/tests/learning/`)
- Analytics surge detection (`backend/tests/analytics/`)

## Things to know (mock / unfinished parts)

- **Auth uses mock users**: `backend/app/api/routes/auth.py` has two hardcoded accounts (`asha_worker_1` / `secret123` with role `ASHA`, and `admin_1` / `admin123` with role `ADMIN`). Replace this with a real database before production use.
- **RAG is mocked**: `backend/app/services/chat_service.py` uses a simple `mock_retrieve` function instead of a real vector database.
- **Analytics route returns sample data**: `GET /api/v1/analytics/trends` returns static example data.
- **SMS and WhatsApp senders need keys**: `channel_adaptor/sms/sender.py` has placeholder API values, and `channel_adaptor/Whatsapp/sender.py` expects credentials passed in.

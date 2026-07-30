# multi-user-ai-agent

Local AI agent w/ per-user chat memory. FastAPI backend + Streamlit frontend, powered by Ollama via LangChain/LangGraph.

## Architecture

- **app.py** — FastAPI backend. Builds a LangChain agent (`create_agent`) on top of `ChatOllama`, exposes `POST /chat/stream`. Two tools available to agent: `current_time`, `word_count`. Conversation memory kept in-process via `InMemorySaver`, keyed by `user_id` (UUID) as LangGraph `thread_id` — each user gets isolated short-term memory.
- **streamlit_app.py** — Streamlit UI. Generates a random `user_id` per browser session, posts chat messages to backend, streams response tokens back into chat window.

## Requirements

- Python >= 3.12
- [uv](https://github.com/astral-sh/uv) for dependency management
- Ollama running locally w/ model `qwen3.5:4b` pulled (see `CHAT_MODEL` in `app.py`)

## Setup

```bash
uv sync
```

## Run

Start backend:

```bash
uv run uvicorn app:app --port 8001
```

Start frontend (separate terminal):

```bash
uv run streamlit run streamlit_app.py
```

Streamlit UI talks to backend at `http://127.0.0.1:8001/chat/stream`.

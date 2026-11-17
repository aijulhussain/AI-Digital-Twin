# Twin — AI Digital Twin

A chatbot that answers questions as you. Visitors chat with your "digital twin" on a web page, and it replies in your voice using a personality you write in plain text. Conversations are remembered per session.

- **Backend:** FastAPI + OpenAI (`gpt-4o-mini`), in [backend/](backend/)
- **Frontend:** Next.js 16 + React 19 + Tailwind CSS v4, in [frontend/](frontend/)

```
Browser (localhost:3000)  ──POST /chat──▶  FastAPI (localhost:8000)  ──▶  OpenAI
                                               │
                                               └─ memory/<session_id>.json
```

## Prerequisites

- Python 3.11+ and [uv](https://docs.astral.sh/uv/)
- Node.js 20+ and npm
- An OpenAI API key

## Setup

### 1. Configure the backend

Create a `.env` file in the project root (it's already gitignored):

```env
OPENAI_API_KEY=sk-...
# Optional: comma-separated list of allowed frontend origins
CORS_ORIGINS=http://localhost:3000
```

Then edit [backend/me.txt](backend/me.txt) and replace the `[Your Name]` placeholders with details about yourself. This file is the system prompt, so it defines who the twin is and how it talks.

### 2. Install dependencies

```bash
# Python (from the project root)
uv sync

# Frontend
cd frontend
npm install
```

## Running locally

Start the backend and frontend in two terminals.

**Backend**: run it from inside `backend/`, because it reads `me.txt` and writes to `../memory` relative to the current folder:

```bash
cd backend
uv run uvicorn server:app --reload
```

The API runs at http://localhost:8000.

**Frontend:**

```bash
cd frontend
npm run dev
```

Open http://localhost:3000 and start chatting.

## API

| Method | Path        | Description                                             |
| ------ | ----------- | ------------------------------------------------------- |
| GET    | `/`         | Service info                                            |
| GET    | `/health`   | Health check                                            |
| POST   | `/chat`     | Send a message; returns the reply and a `session_id`    |
| GET    | `/sessions` | List saved sessions with message count and last message |

Example:

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hi! What do you do?"}'
```

```json
{ "response": "...", "session_id": "3f2c..." }
```

To continue the same conversation, send that `session_id` back with your next message.

## How memory works

Each session's history is saved as JSON in `memory/<session_id>.json`, in the project root. On every request the backend loads the history, prepends the `me.txt` personality as the system message and sends it all to OpenAI. To reset a conversation, delete its file. The frontend keeps the session ID only in page state, so reloading the page starts a new session.

## Project structure

```
twin/
├── backend/
│   ├── server.py          # FastAPI app: chat, memory, sessions
│   ├── me.txt             # Personality / system prompt
│   ├── pyproject.toml
│   └── requirements.txt
├── frontend/
│   ├── app/               # Next.js App Router (layout, page, globals.css)
│   ├── components/twin.tsx  # Chat UI
│   └── next.config.ts     # Tailwind is loaded via @tailwindcss/turbopack
├── memory/                # Created at runtime; conversation history
└── pyproject.toml         # uv workspace root
```

## Notes

- The frontend calls `http://localhost:8000/chat` directly (see [frontend/components/twin.tsx](frontend/components/twin.tsx)). Change this URL when you deploy the backend somewhere else, and add the frontend's URL to `CORS_ORIGINS`.
- Tailwind runs through the `@tailwindcss/turbopack` loader, not PostCSS, so there is no `postcss.config.mjs`.
- `memory/` holds real visitor conversations. Consider adding it to `.gitignore`.

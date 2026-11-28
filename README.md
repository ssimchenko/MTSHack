# MTS EnergyTool — AI Business Consultant

An AI-powered assistant that helps businesses explore energy management solutions through a conversational interface. Built by team **AIblanki** for the MTS AI track at Hack&Change 2026.

The prototype combines a React chat interface, a Go API and a retrieval-augmented generation (RAG) service. It uses a knowledge base to answer questions, maintains conversation history and collects contact details when a client requests a follow-up.

## Features

- Conversational interface with suggested prompts and a lead form.
- Knowledge-base retrieval using BM25 and, when available, vector search and reranking.
- Persistent chat history and applications stored in PostgreSQL.
- Source documents and generation time in a debug panel.
- Explicit confirmation before saving an application.
- Input validation, error handling and protection against concurrent requests within a chat.

## Architecture

```text
React + TypeScript + Vite
        │ HTTP
        ▼
Go API ───── PostgreSQL
        │
        ▼
FastAPI + RAG ── EnergyTool knowledge base
        │
        ▼
OpenAI-compatible model provider
```

The Go service manages chats and applications. The AI service retrieves context and generates responses through a configured external provider.

## My contribution

I worked on the frontend: the chat interface, application form, debug panel, routing, API integration, accessibility fixes and phone number formatting. The project was built as a team; backend and AI work belong to their respective contributors.

## Tech stack

**Frontend:** React, TypeScript, Vite, Vitest  
**Backend:** Go, PostgreSQL  
**AI:** Python, FastAPI, RAG  
**Infrastructure:** Docker Compose

## Run locally

You need Docker Desktop, Node.js 22.12 or newer, and access to an OpenAI-compatible model provider. The AI service also requires the EnergyTool knowledge base. See the [detailed setup guide](docs/SETUP.ru.md) for configuration, knowledge-base setup, API endpoints and troubleshooting.

```powershell
Copy-Item .env.example .env
Copy-Item ai/.env.example ai/.env
# Configure the model provider in ai/.env before starting.
docker compose up --build -d
cd frontend
npm ci
npm run dev
```

Never commit populated `.env` files or API keys. The application is a hackathon prototype; saving a lead records it in the database and does not imply delivery to a manager.

## Checks

```bash
# frontend
cd frontend
npm test
npm run lint
npm run build

# backend, from the repository root
cd backend
go test ./...
go vet ./...

# AI, with ai/requirements.txt installed
cd ../ai
python -m pytest -q
```

## Credits

Created by team AIblanki. This portfolio copy retains the development history and contributor attribution from [qu0ta/MTSHack](https://github.com/qu0ta/MTSHack).

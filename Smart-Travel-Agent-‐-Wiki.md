# Smart Travel Agent

## Overview
A conversational travel planner with a React web interface and a Python backend. Ask travel questions, research destinations, find flight options, and build practical itineraries.

## What it does
- Answers travel questions and helps plan trips.
- Searches the web for current travel information using DuckDuckGo.
- Looks up date-specific flight options using Google Flights via `fast-flights`.
- Streams responses to the React client.
- Includes a standalone Streamlit chat interface.
- Keeps chat state in memory; backend sessions are lost when the server restarts.

## Architecture

```mermaid
flowchart LR
    U[Traveler] --> UI[React + Vite]
    UI -->|SSE chat stream| API[FastAPI]
    S[Streamlit UI] --> Agent
    API --> Agent[LangChain travel agent]
    Agent --> Search[DuckDuckGo search]
    Agent --> Flights[Flight search]
    Agent --> Model[Groq model]
```

## Project layout
- `smart-travel-agent/` — Python backend, agent, tools, middleware, and tests.
- `smart-travel-agent-ui/` — React frontend.
- `.gitignore` — excludes environment files, credentials, dependencies, and generated files.

## Run locally
Start the backend from `smart-travel-agent/`:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn server:app --reload --port 8000
```

Start the frontend from `smart-travel-agent-ui/`:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To use a different backend address, set `VITE_API_BASE_URL` in the frontend environment.

## Configuration and notes
Set `GROQ_API_KEY` in `smart-travel-agent/.env`. Configure `FRONTEND_ORIGINS` on the backend if the frontend is hosted at a different origin. Never commit API keys, `.env` files, or credentials. Flight search results are estimates and should be confirmed before booking.
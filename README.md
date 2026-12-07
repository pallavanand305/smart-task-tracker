# Smart Task Tracker

A simple task-tracking app with a FastAPI backend and a Next.js frontend.

## What it does

- **Backend (FastAPI, in-memory storage)** provides APIs to:
  - list/create projects
  - list/create tasks per project
  - update tasks
  - generate a basic AI-style task intake suggestion (`/api/ai/intake`) using simple keyword rules
- **Frontend (Next.js)** provides the UI for interacting with the tracker.
- Includes Docker Compose to run backend + frontend together.

## Tech stack

- Backend: Python, FastAPI, Pydantic
- Frontend: Next.js, React, TypeScript
- Docker / Docker Compose

## Project layout

- `app/` – FastAPI backend (`app/main.py`, schemas)
- `frontend/` – Next.js frontend
- `tests/` – tests
- `docker-compose.yml` – local stack
- `requirements.txt` – backend dependencies

## Setup

### Prerequisites

- Python 3.x
- Node.js + npm
- (Optional) Docker and Docker Compose

### Backend (local)

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend (local)

```bash
cd frontend
npm install
npm run dev
```

## Run with Docker Compose

```bash
docker compose up --build
```

## Usage example

Create a project:

```bash
curl -X POST http://localhost:8000/api/projects ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Demo Project\"}"
```

Use the intake helper:

```bash
curl -X POST http://localhost:8000/api/ai/intake ^
  -H "Content-Type: application/json" ^
  -d "{\"input\":\"Urgent: fix login bug ASAP\"}"
```

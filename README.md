# Scratch Learning & Game Builder Platform

Full-stack platform for learning Scratch-like programming with tutorials, Blockly drag-and-drop practice, and game preview.

## Tech Stack

- Frontend: Next.js (App Router), React, Tailwind CSS, Blockly, Axios
- Backend: FastAPI, SQLAlchemy, JWT auth, SQLite (dev) / PostgreSQL (prod-ready config)

## Project Structure

```
/scripts
  run-backend.js
  run-frontend.js
/backend
  /app
    /core
    /models
    /routes
    /schemas
    /services
  main.py
/frontend
  /app
  /components
  /lib
  /store
package.json
```

## Quick Start (run both apps)

From the project root (works on Windows, macOS, and Linux):

1. Install root dependencies:
   - `npm install`
2. Set up the backend (first time only):
   - `cd backend`
   - `python -m venv .venv`
   - Windows: `.venv\Scripts\activate`
   - macOS/Linux: `source .venv/bin/activate`
   - `pip install -r requirements.txt`
   - Copy `.env.example` to `.env` and update values
   - `cd ..`
3. Set up the frontend (first time only):
   - `npm install --prefix frontend`
   - Copy `frontend/.env.example` to `frontend/.env.local`
4. Start both servers:
   - `npm run dev`

URLs:

- Frontend: [http://localhost:3000](http://localhost:3000) (Next.js may use 3001 if 3000 is busy)
- Backend: [http://localhost:8000](http://localhost:8000)
- API docs: [http://localhost:8000/docs](http://localhost:8000/docs)

Run backend or frontend individually:

- `npm run dev:backend`
- `npm run dev:frontend`

## Backend Setup

1. Open terminal in `backend`
2. Create virtual environment and install dependencies:
   - `python -m venv .venv`
   - Windows: `.venv\Scripts\activate`
   - macOS/Linux: `source .venv/bin/activate`
   - `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and update values
4. Run API server:
   - From project root: `npm run dev:backend`
   - Or from `backend`: `.venv/bin/python3 -m uvicorn main:app --reload --port 8000`
   - Windows: `.venv\Scripts\python.exe -m uvicorn main:app --reload --port 8000`

API endpoints:

- `POST /auth/signup`
- `POST /auth/login`
- `GET /tutorials`
- `GET /projects`
- `POST /projects`
- `PUT /projects/{project_id}`
- `GET /progress`
- `POST /progress`

## Frontend Setup

1. Open terminal in `frontend`
2. Install dependencies:
   - `npm install`
3. Copy `.env.example` to `.env.local`
4. Run app:
   - From project root: `npm run dev:frontend`
   - Or from `frontend`: `npm run dev`
5. Open [http://localhost:3000](http://localhost:3000)

## Features Included

- JWT signup/login flow
- Dashboard with user projects
- Tutorial page with next/previous + progress tracking
- Functional Blockly practice page
  - Categories: Motion, Looks, Events, Control
  - Blockly to JavaScript generation
  - Run on canvas preview (catch-object style)
  - Save project to backend
  - Export project JSON
- Reusable navigation UI and loading/error states
- Dark mode toggle in practice page

## Environment Variables

Backend (`backend/.env`):

```
APP_NAME=Scratch Learning API
SECRET_KEY=change-me-to-a-long-random-string
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
DATABASE_URL=sqlite:///./scratch_learning.db
CORS_ORIGINS=http://localhost:3000
```

Frontend (`frontend/.env.local`):

```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

## Notes

- `npm run dev` uses cross-platform scripts in `/scripts` to start the Python backend and Next.js frontend together.
- If the frontend runs on port 3001, add it to `CORS_ORIGINS` in `backend/.env` (e.g. `http://localhost:3000,http://localhost:3001`).
- For PostgreSQL, set `DATABASE_URL` like:
  - `postgresql+psycopg2://user:password@localhost:5432/scratch_learning`
- Add `psycopg2-binary` to backend dependencies for PostgreSQL runtime.

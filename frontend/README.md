# CampusConnect frontend

React + Vite frontend for the CampusConnect event discovery API.

## Run locally

1. Start the backend from `backend/backend` with `uvicorn app.main:app --reload`.
2. In this directory, run `npm install` once and then `npm run dev`.
3. Open the local URL printed by Vite. The frontend expects the API at `http://localhost:8000` by default.

Set `VITE_API_URL` in a local `.env` file to use a different API URL. `.env.example` shows the expected setting. When the API cannot be reached, the event list uses sample data for preview; registration requires a running API.

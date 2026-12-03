# CampusConnect

CampusConnect is a campus event discovery and registration app. The project includes a React + Vite frontend, a FastAPI backend, and a Supabase SQL schema.

## Project layout

- `frontend/` — React interface for browsing events, viewing details, bookmarking, and registrations.
- `backend/backend/` — FastAPI app and Supabase-backed API routes.
- `database/schema.sql` — database schema and setup SQL.
- `n/stitch_campusconnect_event_discovery_platform/` — original Stitch screens and design system.

## Run locally

### Backend

1. Configure `backend/backend/.env` with `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`.
2. From `backend/backend`, install requirements and start the API:

   ```powershell
   pip install -r requirements.txt
   uvicorn app.main:app --reload
   ```

   The API runs at `http://localhost:8000`; interactive docs are at `http://localhost:8000/docs`.

### Frontend

From `frontend/`, install dependencies and start Vite:

```powershell
npm install
npm run dev
```

The frontend uses `http://localhost:8000` by default. Set `VITE_API_URL` in `frontend/.env` to point it at a different API. See `frontend/.env.example`.

## Notes

When the API is unavailable, the frontend shows sample events for preview. Registration and personal registrations require the backend and configured Supabase project.

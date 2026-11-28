# Project structure

- `frontend/src/`: React UI, Leaflet map, API client, and shared types.
- `frontend/tests/`: Node test-runner checks for API response validation and UI
  request behavior.
- `backend/app.py`: Flask routes, static-file serving, request limits, and logging.
- `backend/services/`: deterministic intent parsing, geocoding, search, enrichment,
  validation, caching, and provider clients.
- `backend/tests/`: unit, integration, and opt-in live-provider tests.
- `scripts/start-local.ps1`: builds the frontend and starts Flask.
- `Dockerfile` and `render.yaml`: container and Render deployment configuration.

There is no root package manifest. Run pnpm commands inside `frontend/` and
Python commands from the repository root using the project virtualenv.

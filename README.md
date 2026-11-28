# Geozity

Geozity helps people find nearby hospitals, parks, cafes, restaurants,
pharmacies, museums, attractions, libraries, and supermarkets. It resolves a
named area or optional device location, searches live OpenStreetMap-compatible
providers, and shows numbered map pins and place cards.

## Application

The application is split into:

- `frontend/`: React 18, TypeScript, Leaflet, and the browser UI.
- `backend/`: Flask API, deterministic intent parsing, provider clients, and tests.

The application does not require an AI service or an application database.
Addresses and opening hours are community-supplied and may be missing or
outdated. Distances are approximate straight-line distances, not travel times.

See [docs/index.md](docs/index.md) for the engineering guides.

## Start locally on Windows

For a fresh setup:

```powershell
python -m venv backend/.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend/requirements.lock.txt
Push-Location frontend
pnpm install --frozen-lockfile
Pop-Location
.\scripts\start-local.ps1
```

Open http://127.0.0.1:5000/. The startup script builds the frontend and runs
the Flask server. Copy `.env.example` to `.env.local` only when upstream
configuration needs to be changed.

## Verification

```powershell
.\backend\.venv\Scripts\python.exe -m pytest backend -q
Push-Location frontend
pnpm test
pnpm typecheck
pnpm build
Pop-Location
.\backend\.venv\Scripts\python.exe -m pip check
```

The default checks do not call live providers. The opt-in live checks are:

```powershell
.\backend\.venv\Scripts\python.exe -m pytest backend/tests/test_live_osm.py --live -q -s
```

## API

`POST /api/chat` accepts a message, optional device coordinates, and optional
conversation context. It returns one of `ready`, `needs_location`,
`unsupported_category`, `location_not_found`, or `no_results`. Invalid
requests return HTTP 400; provider failures return HTTP 503.

`GET /api/health` confirms that the Flask process is running. It does not
prove that external providers are available.

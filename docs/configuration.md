# Configuration

Copy `.env.example` to `.env.local` when local overrides are needed. Never
commit credentials. `PORT` controls the Flask port. `GEOAPIFY_API_KEY` enables
the optional Geoapify path; otherwise the configured public OSM-compatible
providers are used. `NOMINATIM_URL`, `OVERPASS_URLS`, and `PHOTON_URL` can
replace their default endpoints.

`ALLOWED_ORIGINS` is an explicit comma-separated list of browser origins for
cross-origin API requests. Direct local startup binds to `127.0.0.1`.
`FLASK_ENV` and `OPENAI_API_KEY` remain compatibility examples and do not
enable an AI service.

Provider responses are cached in memory for a bounded period. Public provider
usage rules and identification requirements still apply; do not scale this
application against free public endpoints as though they were contracted
services.

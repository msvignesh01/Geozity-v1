# Architecture

The browser application in `frontend/` sends `/api/chat` requests to Flask.
Flask parses intent, resolves a named location when needed, queries bounded
provider clients, enriches results where possible, and returns a stable JSON
contract. Flask also serves the built frontend in production.

Provider clients use bounded caches and request limits. The application does
not persist user conversations or require an application database.

The intent parser recognizes supported categories and follow-up references.
Nominatim resolves named locations, Overpass and Photon provide fallback search
paths, Geoapify is used when configured, and Wikipedia/Wikidata enrichment is
optional. Provider failures are reported explicitly rather than converted into
invented results.

The frontend keeps conversation state and the current map selection in browser
memory. Device location is optional and is requested only when the user
chooses that control.

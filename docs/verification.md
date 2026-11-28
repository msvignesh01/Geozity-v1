# Verification

Run the repeatable checks from the repository root:

```powershell
.\backend\.venv\Scripts\python.exe -m pytest backend -q
Push-Location frontend
pnpm test
pnpm typecheck
pnpm build
Pop-Location
.\backend\.venv\Scripts\python.exe -m pip check
```

Live provider checks are separate and require explicit opt-in:

```powershell
.\backend\.venv\Scripts\python.exe -m pytest backend/tests/test_live_osm.py --live -q -s
```

The default backend suite does not make external HTTP calls. Frontend tests
use Node's built-in test runner. `pnpm typecheck` uses strict TypeScript
checking, and `pnpm build` verifies the deployable static bundle.

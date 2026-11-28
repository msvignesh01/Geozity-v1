# Developer setup

The preserved application uses Python 3.11+, Node.js, and pnpm. Install the
locked dependencies before starting local development:

```powershell
python -m venv backend/.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend/requirements.lock.txt
Push-Location frontend
pnpm install --frozen-lockfile
Pop-Location
```

Run `.\scripts\start-local.ps1` from the repository root and open
http://127.0.0.1:5000/. The script builds `frontend/` and starts Flask, so
the browser and API share one origin.

For separate development, run Flask with
`.\backend\.venv\Scripts\python.exe backend/app.py` and Vite from `frontend/`.
Vite forwards `/api` requests to port 5000. The backend can also be started
directly with `.\backend\.venv\Scripts\python.exe backend/app.py`.

Copy `.env.example` to `.env.local` only when replacing provider endpoints or
configuring an optional Geoapify key. Never commit `.env.local`.

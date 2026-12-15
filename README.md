# JXE-GLORY-V3.2 — Railway Ready (Unlimited)

## Deploy on Railway

1. Upload this folder / connect GitHub repo.
2. Railway will detect `railway.toml` + `Procfile`.
3. Set environment variables if needed:
   - `PORT` (auto-set by Railway)
   - `ADMIN_PASSWORD` (default: `JXE`)
4. Deploy. Open the generated URL.

## Features
- All credits unlimited (no deduction on guild start)
- New users start with 999999999 credits
- `MAX_CONCURRENT_MATCHES = 0` (unlimited concurrent matches)
- **All files are at project root** — no nested `templates/` or `assets/` folders
- HTML files + `guild-emblem.png` sit directly in the root
- aiohttp web server, binds to `0.0.0.0:$PORT`

## Default Admin
- Username: `admin`
- Password: value of `ADMIN_PASSWORD` env (default `JXE`)

## Local run
```bash
pip install -r requirements.txt
python app.py
```

# Setup

## Requirements

- Python 3.12+
- `ffmpeg` (video reports / Whisper decode)
- Optional: Tesseract OCR (only if not using Gemini)
- Optional: `VEHICLE_LOOKUP_API_KEY` for live APIVehiculo lookups
- Gmail app password in `SMTP_PASSWORD` to email PDF reports

## Local

```bash
git clone https://github.com/arnaugarcia/rodi-vision-api.git
cd rodi-vision-api
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# set GEMINI_API_KEY=
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## Docker

```bash
cp .env.example .env
docker compose up --build
```

Data (SQLite + images) lives under `RODI_DATA_DIR` (default `./data`).

## Environment

| Variable | Default | Purpose |
|----------|---------|---------|
| `GEMINI_API_KEY` | — | Gemini vision / plate OCR |
| `TYRE_VISION_PROVIDER` | `gemini` | `gemini` \| `tesseract` |
| `VEHICLE_OCR_PROVIDER` | falls back to tyre provider | Plate OCR adapter |
| `VEHICLE_LOOKUP_PROVIDER` | `mock` | `mock` \| `http` |
| `VEHICLE_LOOKUP_URL` | APIVehiculo lookup URL | HTTP plate API |
| `VEHICLE_LOOKUP_API_KEY` | — | Bearer token for HTTP lookup |
| `VEHICLE_LOOKUP_COUNTRY` | `ES` | Plate country |
| `VEHICLE_LOOKUP_CACHE_TTL_HOURS` | `720` | Plate cache TTL (`0` = forever) |
| `RODI_DATA_DIR` | `./data` | SQLite + uploaded images |
| `LOG_LEVEL` | `INFO` | Server logging |
| `WHISPER_MODEL` | `base` | faster-whisper size (`tiny`/`base`/…) |
| `WHISPER_LANGUAGE` | — | e.g. `es` |
| `REPORT_EMAIL_TO` | `arnau.garcia.gallego@gmail.com` | PDF recipient |
| `SMTP_HOST` | `smtp.gmail.com` | SMTP server |
| `SMTP_USER` / `SMTP_PASSWORD` | — | Gmail + app password |

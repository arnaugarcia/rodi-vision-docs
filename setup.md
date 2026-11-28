# Setup

## Requirements

- Python 3.12+
- `ffmpeg` (video reports / Whisper decode)
- Optional: Tesseract OCR (only if not using Gemini)
- Optional: `VEHICLE_LOOKUP_API_KEY` for live APIVehiculo lookups
- Free Resend API key (`RESEND_API_KEY`) to email PDF reports — https://resend.com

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

Maps host **80 → 8000**. Data (SQLite + images) lives under `RODI_DATA_DIR` (default `./data`).

## VPS deploy (Clouding Alpine + Docker)

```bash
ssh root@YOUR_VPS_IP
cd /root/rodi-vision-api   # or wherever the clone lives
git pull origin main
# ensure .env has GEMINI_API_KEY, SMTP_*, WHISPER_*, REPORT_EMAIL_TO
docker compose up -d --build
curl -s http://127.0.0.1/api/health
```

Open `http://YOUR_VPS_IP/docs`. For phone camera over HTTPS, put Cloudflare Tunnel (or similar) in front of port 80.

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
| `REPORT_VIDEO_MAX_MB` | `40` | Max upload size (HTTP 413 if larger) |
| `PUBLIC_BASE_URL` | VPS / localhost | Base for email/PDF video links |
| `VIDEO_STORAGE` | `auto` | `auto` \| `local` \| `s3` (R2) |
| `S3_*` | — | Optional Cloudflare R2 / S3 upload |
| `EMAIL_PROVIDER` | `resend` | `resend` (free) \| `smtp` |
| `RESEND_API_KEY` | — | Free key from https://resend.com/api-keys |
| `SMTP_*` | Resend defaults | Only if `EMAIL_PROVIDER=smtp` |

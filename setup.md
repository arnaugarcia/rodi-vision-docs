# Setup

For the **live cloud** stack (VPS + Tunnel + R2 + Expo → cloud API), see **[deploy.md](deploy.md)** first.

## Requirements

### API

- Python 3.12+
- `ffmpeg` (video reports / Whisper decode)
- Optional: Tesseract OCR (only if not using Gemini)
- Optional: `VEHICLE_LOOKUP_API_KEY` for live APIVehiculo lookups
- Free Resend API key (`RESEND_API_KEY`) to email PDF reports — https://resend.com

### UI

- Node 20+ / npm
- Xcode (iOS) or Android Studio for device builds
- Expo SDK 58 — see [ui/README.md](ui/README.md)

## API — local

```bash
git clone https://github.com/arnaugarcia/rodi-vision-api.git
cd rodi-vision-api
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# set GEMINI_API_KEY=
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

- Swagger: http://localhost:8000/docs
- Health: http://localhost:8000/api/health

## API — Docker

```bash
cp .env.example .env
docker compose up --build
```

Maps host **80 → 8000**. Data (SQLite + images) lives under `RODI_DATA_DIR` (default `./data`).

## API — VPS deploy (Clouding Alpine + Docker)

Production lives at **`/opt/rodi-vision-api`** on `93.189.91.223` (see [deploy.md](deploy.md)). Current API: **0.7.6**.

```bash
ssh root@YOUR_VPS_IP
cd /opt/rodi-vision-api
# preferred on tiny disk: rsync/hot-copy app/ into the running container, then restart
# or: git pull && docker compose up -d --build
curl -s http://127.0.0.1/api/health
curl -s http://127.0.0.1/openapi.json | python3 -c "import sys,json; print(json.load(sys.stdin)['info']['version'])"
```

Open `http://YOUR_VPS_IP/docs`. For phone camera over HTTPS, run **Cloudflare Tunnel** in front of port 80.

## UI — local (points at cloud by default)

```bash
git clone https://github.com/arnaugarcia/rodi-vision-ui.git
cd rodi-vision-ui
npm install
cp .env.example .env   # optional — default API URL is the Cloudflare tunnel
npx expo start
```

Override only when hitting a local API:

```bash
EXPO_PUBLIC_API_URL=http://192.168.x.x:8000 npx expo start
```

## Environment (API)

Synced with `.env.example` in the API repo.

### Vision / vehicles

| Variable | Default | Purpose |
|----------|---------|---------|
| `GEMINI_API_KEY` | — | Gemini vision / plate OCR |
| `GEMINI_VISION_MODEL` | lite model | e.g. `gemini-3.5-flash-lite` |
| `GEMINI_IMAGE_MAX_SIDE` | `768` | Resize before upload |
| `GEMINI_JPEG_QUALITY` | `60` | JPEG quality after resize |
| `TYRE_VISION_PROVIDER` | `gemini` | `gemini` | `tesseract` |
| `VEHICLE_OCR_PROVIDER` | falls back to tyre provider | Plate OCR adapter |
| `VEHICLE_LOOKUP_PROVIDER` | `mock` | `mock` | `http` |
| `VEHICLE_LOOKUP_URL` | APIVehiculo lookup URL | HTTP plate API |
| `VEHICLE_LOOKUP_API_KEY` | — | Bearer token for HTTP lookup |
| `VEHICLE_LOOKUP_COUNTRY` | `ES` | Plate country |
| `VEHICLE_LOOKUP_CACHE_TTL_HOURS` | `720` | Plate cache TTL (`0` = forever) |
| `RODI_DATA_DIR` | `./data` | SQLite + uploaded media |
| `LOG_LEVEL` | `INFO` | Server logging |

### Reports / Whisper / media

| Variable | Default | Purpose |
|----------|---------|---------|
| `WHISPER_MODEL` | `base` | faster-whisper size |
| `WHISPER_DEVICE` | `cpu` | |
| `WHISPER_COMPUTE_TYPE` | `int8` | |
| `WHISPER_LANGUAGE` | — | e.g. `es` |
| `REPORT_EXTRACTION_PROVIDER` | `gemini` | Findings / km extraction |
| `REPORT_VIDEO_MAX_MB` | `40` | Max upload size (HTTP 413) |
| `REPORT_VIDEO_RETENTION_HOURS` | `12` | Drop old videos/frames (PDF kept) |
| `REPORT_VIDEO_KEEP_LATEST` | `2` | Always keep media for N newest reports |
| `MEDIA_PRUNE_INTERVAL_MINUTES` | `15` | Background prune ticker |
| `IMAGE_RETENTION_HOURS` | `24` | Plate image retention |
| `IMAGE_KEEP_LATEST` | `10` | Keep newest plate images |
| `PUBLIC_BASE_URL` | VPS / localhost | Base for email/PDF video links (fallback) |

### R2 / S3 video storage

| Variable | Default | Purpose |
|----------|---------|---------|
| `VIDEO_STORAGE` | `auto` | `auto` | `local` | `s3` |
| `S3_ENDPOINT` | — | e.g. `https://<ACCOUNT_ID>.r2.cloudflarestorage.com` |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | — | R2 S3 credentials |
| `S3_BUCKET` | — | e.g. `rodi-videos` |
| `S3_REGION` | `auto` | R2 region alias |
| `S3_PUBLIC_BASE_URL` | — | e.g. `https://pub-….r2.dev` |

### Email

| Variable | Default | Purpose |
|----------|---------|---------|
| `REPORT_EMAIL_TO` | demo inbox | Default PDF recipient |
| `EMAIL_PROVIDER` | `resend` | `resend` | `smtp` |
| `RESEND_API_KEY` | — | https://resend.com/api-keys |
| `RESEND_FROM` | `onboarding@resend.dev` | Until domain verified |
| `SMTP_*` | — | Only if `EMAIL_PROVIDER=smtp` |

## Environment (UI)

| Variable | Default | Purpose |
|----------|---------|---------|
| `EXPO_PUBLIC_API_URL` | Cloudflare tunnel URL | API base used by the OpenAPI client |
| `EXPO_PUBLIC_META_APP_ID` | — | Meta Wearables (optional) |
| `EXPO_PUBLIC_META_CLIENT_TOKEN` | — | Meta DAT token (optional) |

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

## API — Docker

```bash
cp .env.example .env
docker compose up --build
```

Maps host **80 → 8000**. Data (SQLite + images) lives under `RODI_DATA_DIR` (default `./data`).

## API — VPS deploy (Clouding Alpine + Docker)

Production lives at **`/opt/rodi-vision-api`** on `93.189.91.223` (see [deploy.md](deploy.md)).

```bash
ssh root@YOUR_VPS_IP
cd /opt/rodi-vision-api
git pull origin main
# ensure .env has GEMINI_API_KEY, RESEND_*, S3_*, WHISPER_*, REPORT_EMAIL_TO
docker compose up -d --build   # or hot-copy modules if OOM
curl -s http://127.0.0.1/api/health
```

Open `http://YOUR_VPS_IP/docs`. For phone camera over HTTPS, run **Cloudflare Tunnel** in front of port 80 (already used in demos).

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
| `PUBLIC_BASE_URL` | VPS / localhost | Base for email/PDF video links (fallback) |
| `VIDEO_STORAGE` | `auto` | `auto` \| `local` \| `s3` (R2) |
| `S3_ENDPOINT` | — | e.g. `https://<ACCOUNT_ID>.r2.cloudflarestorage.com` |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | — | R2 S3 credentials |
| `S3_BUCKET` | — | e.g. `rodi-videos` |
| `S3_REGION` | `auto` | R2 region alias |
| `S3_PUBLIC_BASE_URL` | — | e.g. `https://pub-….r2.dev` |
| `EMAIL_PROVIDER` | `resend` | `resend` (free) \| `smtp` — branded HTML + PDF on generate |
| `RESEND_API_KEY` | — | Free key from https://resend.com/api-keys |
| `RESEND_FROM` / `SMTP_FROM` | `Rodi Vision <onboarding@resend.dev>` | From header (verify domain for production) |
| `SMTP_*` | Resend defaults | Only if `EMAIL_PROVIDER=smtp` |

## Environment (UI)

| Variable | Default | Purpose |
|----------|---------|---------|
| `EXPO_PUBLIC_API_URL` | Cloudflare tunnel URL | API base used by the OpenAPI client |
| `EXPO_PUBLIC_META_APP_ID` | — | Meta Wearables (optional) |
| `EXPO_PUBLIC_META_CLIENT_TOKEN` | — | Meta DAT token (optional) |

# Cloud deployment (live)

Rodi Vision is running in the cloud for HackEPS demos. The **operator UI** (Expo app on phone) calls the **API** over HTTPS; videos land on **Cloudflare R2**.

```
┌─────────────────────┐     HTTPS      ┌──────────────────────────────┐
│  Rodi Vision UI     │ ─────────────► │  Cloudflare Tunnel           │
│  (Expo / iOS)       │                │  web-seminar-controller-…    │
└─────────────────────┘                │  .trycloudflare.com          │
                                       └──────────────┬───────────────┘
                                                      │
                                                      ▼
                                       ┌──────────────────────────────┐
                                       │  Clouding VPS (Alpine)       │
                                       │  93.189.91.223               │
                                       │  Docker · rodi-api :80→8000  │
                                       └──────────────┬───────────────┘
                                                      │ S3 API (OpenSSL)
                                                      ▼
                                       ┌──────────────────────────────┐
                                       │  Cloudflare R2               │
                                       │  bucket rodi-videos          │
                                       │  pub-….r2.dev (public read)  │
                                       └──────────────────────────────┘
```

## Live URLs

API version on VPS: **0.7.6** (`GET /openapi.json` → `info.version`). Video upload is **analyze-only**; PDF via `POST …/reports/{reportId}` — see [api/reports.md](api/reports.md).

| Surface | URL | Notes |
|---------|-----|--------|
| **API (HTTPS, phone / UI default)** | https://web-seminar-controller-polyester.trycloudflare.com | Cloudflare quick tunnel → VPS. Use this from the Expo app. |
| **API health (tunnel)** | https://web-seminar-controller-polyester.trycloudflare.com/api/health | Expect `{"status":"ok"}` |
| **Swagger (tunnel)** | https://web-seminar-controller-polyester.trycloudflare.com/docs | |
| **API (HTTP, VPS direct)** | http://93.189.91.223 | Same Docker service; fine for laptops, not ideal for phone camera |
| **Swagger (VPS)** | http://93.189.91.223/docs | |
| **360 videos (R2 public)** | https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev | Object keys like `inspections/…/….mp4` |
| **Docs** | https://github.com/arnaugarcia/rodi-vision-docs | This repo |
| **API code** | https://github.com/arnaugarcia/rodi-vision-api | |
| **UI code** | https://github.com/arnaugarcia/rodi-vision-ui | Defaults `EXPO_PUBLIC_API_URL` to the tunnel |

> **Tunnel hostname:** `*.trycloudflare.com` URLs change if the `cloudflared` process is restarted without a named tunnel. After a restart, update `EXPO_PUBLIC_API_URL` in the UI (and `openapi:fetch` in `package.json`) to the new hostname.

## What runs where

| Component | Host | How |
|-----------|------|-----|
| FastAPI + Whisper + PDF + Resend | Clouding VPS Docker (`rodi-api`) | `docker compose` under `/opt/rodi-vision-api` |
| SQLite + plate images | VPS Docker volume `rodi-data` | `/app/data` |
| HTTPS edge | Cloudflare Tunnel | `cloudflared` on (or toward) the VPS |
| 360 / walk-around video files | Cloudflare R2 `rodi-videos` | Upload via S3 API; public GET via `S3_PUBLIC_BASE_URL` |
| PDF email | Resend | `EMAIL_PROVIDER=resend` |
| Operator UI | Operator’s phone | Expo / native build; **not** hosted as a website — it is a client of the cloud API |

## VPS notes

- Path: `/opt/rodi-vision-api`
- Disk is small (~4.6 G): prefer **hot-copy** of Python modules into the running container when a full `docker compose build` OOMs.
- Media prune every ~15 minutes; video uploads capped at **40 MB**.
- R2 TLS: use **OpenSSL** clients (container OpenSSL 3.x is fine). LibreSSL (`/usr/bin/curl` on some macOS) fails handshake to `*.r2.cloudflarestorage.com`.

### Env highlights (production)

```bash
PUBLIC_BASE_URL=http://93.189.91.223
VIDEO_STORAGE=auto
S3_ENDPOINT=https://<ACCOUNT_ID>.r2.cloudflarestorage.com
S3_BUCKET=rodi-videos
S3_PUBLIC_BASE_URL=https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_…
REPORT_EMAIL_TO=arnau.garcia.gallego@gmail.com
```

## UI → cloud

The UI ships with:

```ts
// src/inspection/adapters/http/createGeneratedClients.ts
const DEFAULT_API_URL = 'https://web-seminar-controller-polyester.trycloudflare.com';
```

So a stock build already targets the cloud API. Override with `.env` only for local backends.

## Smoke checks

```bash
curl -sS https://web-seminar-controller-polyester.trycloudflare.com/api/health
curl -sS http://93.189.91.223/api/health
# After an inspection, PDF should link a URL under:
# https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev/...
```

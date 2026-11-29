# Reports API

Reports are **always scoped to a registered vehicle**.

Pipeline:

1. **Upload** — `POST …/reports/video` stores the clip and always starts **analyze only** (Whisper → findings / km → publish playable URL). There is **no** `generateReport` flag.
2. **Generate** — when `canGenerateReport` is true, `POST …/reports/{reportId}` builds the Rodi PDF and emails it (Resend by default).

Operator sequence: [flows/inspection.md](../flows/inspection.md).

## Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Video accepted, work not started |
| `processing` | Analyze or PDF generation in progress |
| `analyzed` | Transcript / findings / video URL ready — **no PDF yet** |
| `ready` | PDF built (and email attempted) |
| `failed` | Pipeline error — see `error` |

### `canGenerateReport`

Returned on every report GET (and on vehicle `latestReport`).

| When | Value |
|------|--------|
| `status=processing` | `false` |
| `status=analyzed` | `true` |
| `status=ready` | `true` (regenerate allowed) |
| `pending` / `failed` with video present | `true` |
| otherwise | `false` |

---

## `POST /api/vehicles/{vehicleId}/reports/video`

Upload the inspection / 360 video and start analysis only (no PDF).

### Request

`multipart/form-data` — schema **`CreateVideoReportRequest`**

| Field | Required | Notes |
|-------|----------|--------|
| `file` | yes | Video (`mp4`, `mov`, `webm`, `mkv`, `avi`, `m4v`). Max `REPORT_VIDEO_MAX_MB` (default **40**) |
| `emailTo` | no | Override recipient (default `REPORT_EMAIL_TO`) |

### Response `202` — `ReportAcceptedResponse`

```json
{
  "reportId": "93fb7042-232a-42b9-a4d4-1e7c0495e214",
  "status": "pending",
  "emailTo": "arnau.garcia.gallego@gmail.com",
  "message": "Video accepted — analysis started (no PDF yet). ..."
}
```

Poll `GET .../reports/{reportId}`.

### Errors

| Code | Meaning |
|------|---------|
| 400 | Unsupported type / empty file |
| 404 | Unknown vehicle |
| 413 | Video / body too large |

### cURL

```bash
curl -X POST http://localhost:8000/api/vehicles/<vehicleId>/reports/video \
  -F "file=@walkaround.mp4" \
  -F "emailTo=cliente@email.com"
```

---

## `GET /api/vehicles/{vehicleId}/reports`

List all reports for the vehicle (newest first). Each item is a full **`ReportStatusResponse`**.

---

## `GET /api/vehicles/{vehicleId}/reports/{reportId}`

Status / transcript / findings. Use this to know when a PDF can be requested.

### Important fields (`ReportStatusResponse`)

| Field | Meaning |
|-------|---------|
| `status` | `pending` \| `processing` \| `analyzed` \| `ready` \| `failed` |
| `canGenerateReport` | `true` when `POST .../reports/{reportId}` is allowed |
| `videoUploaded` | Video is stored / playable |
| `videoUrl` | External playback URL (API or R2/S3) |
| `pdfReady` | PDF file exists and status is `ready` |
| `emailSent` | Email dispatch succeeded |
| `findings` / `transcript` / `kilometers` | Filled after analysis |
| `extras` | e.g. storage metadata |

### Finding object

| Field | Notes |
|-------|--------|
| `kind` | Classification |
| `text` | Description |
| `timestampSec` | Offset in the video |
| `severity` | Optional |
| `framePath` | Server-side evidence frame path (when extracted) |

### Example (analyzed, PDF not yet)

```json
{
  "reportId": "93fb7042-232a-42b9-a4d4-1e7c0495e214",
  "status": "analyzed",
  "vehicleId": "eac5e362-a5dd-440b-931b-b58013de0508",
  "kilometers": null,
  "findings": [],
  "transcript": "...",
  "emailTo": "arnau.garcia.gallego@gmail.com",
  "emailSent": false,
  "pdfReady": false,
  "videoUrl": "https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev/inspections/…/….mp4",
  "videoUploaded": true,
  "canGenerateReport": true,
  "error": null,
  "createdAt": "2026-11-28T22:11:29.585380+00:00",
  "updatedAt": "2026-11-28T22:11:39.453010+00:00",
  "extras": {}
}
```

---

## `POST /api/vehicles/{vehicleId}/reports/{reportId}` {#email-generate-step}

Build the Rodi PDF and email it.

Call after `POST .../video`, when GET shows `canGenerateReport: true` (typically `status=analyzed`).

### Request

Optional multipart / form — schema **`GenerateReportRequest`**

| Field | Required | Notes |
|-------|----------|--------|
| `emailTo` | no | Override recipient before generating |

### Response `202` — `ReportAcceptedResponse`

```json
{
  "reportId": "93fb7042-232a-42b9-a4d4-1e7c0495e214",
  "status": "analyzed",
  "emailTo": "arnau.garcia.gallego@gmail.com",
  "message": "PDF generation started. Poll GET ... until status=ready."
}
```

### Email (generate step)

- Provider: **Resend** by default (`EMAIL_PROVIDER=resend`) — free tier ~100/day.
- Sends **Rodi-branded HTML** (yellow / charcoal, summary chips, findings, transcript) + plain-text fallback + **PDF attachment**.
- Unverified Resend domain can only deliver to the account inbox (`REPORT_EMAIL_TO` / signup address).
- HTTP client must send a non-default User-Agent (Cloudflare 1010 blocks Python urllib).

### Errors

| Code | When |
|------|------|
| 409 | Still `processing`, or cannot generate yet |
| 404 | Unknown vehicle or report |

### cURL

```bash
curl -X POST http://localhost:8000/api/vehicles/<vehicleId>/reports/<reportId>
```

---

## `GET /api/vehicles/{vehicleId}/reports/{reportId}/pdf`

Download the generated PDF when `pdfReady` / `status=ready`.

## `GET /api/vehicles/{vehicleId}/reports/{reportId}/video`

Play the inspection / 360 video (inline). **Redirects** to cloud object storage when uploaded to R2/S3 (`S3_PUBLIC_BASE_URL`).

---

## Deferred flow

```text
POST .../reports/video
        │
        ▼
GET  .../reports/{id}   until status=analyzed
                        and canGenerateReport=true
        │
        ▼
POST .../reports/{id}   → PDF + email
        │
        ▼
GET  .../reports/{id}   until status=ready
GET  .../reports/{id}/pdf
GET  .../reports/{id}/video
```

## Video storage (R2)

When `VIDEO_STORAGE=auto|s3` and `S3_*` are set:

1. After analyze, the clip is uploaded to Cloudflare R2 (`rodi-videos`).
2. `videoUrl` becomes the public `S3_PUBLIC_BASE_URL` object URL.
3. Local file on the VPS is **deleted** after a successful upload (disk is tight).
4. PDF / email link that public URL.

TLS to R2 needs **OpenSSL** (LibreSSL handshake fails). See [deploy.md](../deploy.md).

## PDF contents

1. Rodi-branded chrome (yellow / charcoal)
2. Link to 360 / walk-around video (when `videoUrl` is set)
3. Vehicle summary (plate, brand, model, VIN, …)
4. Tyres table (position, size, brand, DOT, completeness)
5. Voice findings + transcript + evidence frames

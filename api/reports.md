# Reports API

Reports are **always scoped to a registered vehicle**.

Walk-around / 360 video → Whisper transcription → defect / km extraction → (optional) PDF + email.

You can either:

- **One shot** — upload video and generate the PDF/email immediately (`generateReport=true`, default). **This is what the Expo UI does** on Envío.
- **Deferred** — upload + analyze first (`generateReport=false`), then `POST …/reports/{reportId}` when ready. Supported by the API; not used by the current app.

Operator sequence: [flows/inspection.md](../flows/inspection.md).

## Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Video accepted, work not started |
| `processing` | Analyze or PDF generation in progress |
| `analyzed` | Transcript / findings / video URL ready — **no PDF yet** |
| `ready` | PDF built (and email attempted) |
| `failed` | Pipeline error — see `error` |

## `POST /api/vehicles/{vehicleId}/reports/video`

Upload the inspection video. Optionally start full PDF generation.

### Request

`multipart/form-data`

| Field | Required | Notes |
|-------|----------|--------|
| `file` | yes | Video (`mp4`, `mov`, `webm`, `mkv`, `avi`, `m4v`). Max `REPORT_VIDEO_MAX_MB` (default 40) |
| `emailTo` | no | Override recipient (default `REPORT_EMAIL_TO`) |
| `generateReport` | no | `true` (default) = analyze **+** PDF + email. `false` = analyze only |

### Response `202`

```json
{
  "reportId": "93fb7042-232a-42b9-a4d4-1e7c0495e214",
  "status": "pending",
  "emailTo": "arnau.garcia.gallego@gmail.com",
  "generateReport": false,
  "message": "Video accepted — analysis started (no PDF yet). ..."
}
```

Poll `GET .../reports/{reportId}`.

### cURL

```bash
# Analyze only (defer PDF)
curl -X POST http://localhost:8000/api/vehicles/<vehicleId>/reports/video \
  -F "file=@walkaround.mp4" \
  -F "generateReport=false"

# Full pipeline (previous behaviour)
curl -X POST http://localhost:8000/api/vehicles/<vehicleId>/reports/video \
  -F "file=@walkaround.mp4"
```

## `GET /api/vehicles/{vehicleId}/reports`

List all reports for the vehicle (newest first).

## `GET /api/vehicles/{vehicleId}/reports/{reportId}`

Status / transcript / findings. Use this to know when a PDF can be requested — **no separate check endpoint**.

### Important fields

| Field | Meaning |
|-------|---------|
| `status` | `pending` \| `processing` \| `analyzed` \| `ready` \| `failed` |
| `canGenerateReport` | `true` when `POST .../reports/{reportId}` is allowed |
| `videoUploaded` | Video is stored / playable |
| `videoUrl` | External playback URL (API or R2/S3) |
| `pdfReady` | PDF file exists and status is `ready` |
| `emailSent` | Email dispatch succeeded |
| `findings` / `transcript` / `kilometers` | Filled after analysis |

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
  "videoUrl": "http://93.189.91.223/api/vehicles/.../reports/.../video",
  "videoUploaded": true,
  "canGenerateReport": true,
  "error": null,
  "createdAt": "2026-11-28T22:11:29.585380+00:00",
  "updatedAt": "2026-11-28T22:11:39.453010+00:00",
  "extras": {}
}
```

## `POST /api/vehicles/{vehicleId}/reports/{reportId}`

Build the Rodi PDF and email it.

Call after `POST .../video` with `generateReport=false`, when GET shows `canGenerateReport: true` (typically `status=analyzed`).

### Request

Optional multipart / form:

| Field | Required | Notes |
|-------|----------|--------|
| `emailTo` | no | Override recipient before generating |

### Response `202`

```json
{
  "reportId": "93fb7042-232a-42b9-a4d4-1e7c0495e214",
  "status": "analyzed",
  "emailTo": "arnau.garcia.gallego@gmail.com",
  "generateReport": true,
  "message": "PDF generation started. Poll GET ... until status=ready."
}
```

### Errors

| Code | When |
|------|------|
| 409 | Still `processing`, or no video / not ready to generate |
| 404 | Unknown vehicle or report |

### cURL

```bash
curl -X POST http://localhost:8000/api/vehicles/<vehicleId>/reports/<reportId>
```

## `GET /api/vehicles/{vehicleId}/reports/{reportId}/pdf`

Download the generated PDF when `pdfReady` / `status=ready`.

## `GET /api/vehicles/{vehicleId}/reports/{reportId}/video`

Play the inspection / 360 video (inline). Redirects to cloud object storage when uploaded to R2/S3.

## Deferred flow

```text
POST .../reports/video  (generateReport=false)
        │
        ▼
GET  .../reports/{id}   until status=analyzed
                        and canGenerateReport=true
        │
        ▼
POST .../reports/{id}
        │
        ▼
GET  .../reports/{id}   until status=ready
GET  .../reports/{id}/pdf
GET  .../reports/{id}/video
```

## PDF contents

1. Rodi-branded chrome (yellow / charcoal)
2. Link to 360 / walk-around video (when `videoUrl` is set)
3. Vehicle summary (plate, brand, model, VIN, …)
4. Tyres table (position, size, brand, DOT, completeness)
5. Voice findings + transcript + evidence frames

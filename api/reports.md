# Reports API

Walk-around video → Whisper transcription → defect / km extraction → PDF with frames → email.

## `POST /api/reports/video`

Multipart:

| Field | Required | Notes |
|-------|----------|--------|
| `file` | yes | Video (`mp4`, `mov`, `webm`, `mkv`, `avi`, `m4v`) |
| `vehicleId` | no | Link to a registered vehicle |
| `emailTo` | no | Override recipient (default `REPORT_EMAIL_TO`) |

**202 Accepted**

```json
{
  "reportId": "…",
  "status": "pending",
  "emailTo": "arnau.garcia.gallego@gmail.com",
  "message": "Processing started…"
}
```

Processing runs in the background (Whisper can take a while on CPU). Watch server logs (`rodi.reports.*`).

## `GET /api/reports/{reportId}`

Status: `pending` → `processing` → `ready` | `failed`. Includes transcript, findings, kilometers, `emailSent`, `pdfReady`.

## `GET /api/reports/{reportId}/pdf`

Download the generated PDF when `pdfReady` is true.

## Pipeline

1. Persist video under `data/reports/{id}/`
2. **faster-whisper** transcription (segment timestamps)
3. Gemini (or heuristic) extracts defects + kilometers + extras
4. **ffmpeg** grabs a JPEG at each finding timestamp
5. **reportlab** builds PDF with transcript, findings table, frames
6. SMTP emails the PDF to `REPORT_EMAIL_TO` (Gmail app password via `SMTP_*`)

## Env

| Variable | Default | Purpose |
|----------|---------|---------|
| `WHISPER_MODEL` | `base` | `tiny` / `base` / `small`… |
| `WHISPER_LANGUAGE` | — | e.g. `es` |
| `REPORT_EMAIL_TO` | `arnau.garcia.gallego@gmail.com` | Recipient |
| `SMTP_HOST` | `smtp.gmail.com` | |
| `SMTP_USER` / `SMTP_PASSWORD` | — | Gmail + app password |
| `LOG_LEVEL` | `INFO` | Server logs |

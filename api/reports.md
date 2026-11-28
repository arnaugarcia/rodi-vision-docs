# Reports API

Reports are **always scoped to a registered vehicle**.

Walk-around video → Whisper transcription → defect / km extraction → PDF (vehicle + tyres + frames) → email.

## `POST /api/vehicles/{vehicleId}/reports/video`

Multipart:

| Field | Required | Notes |
|-------|----------|--------|
| `file` | yes | Video (`mp4`, `mov`, `webm`, `mkv`, `avi`, `m4v`) |
| `emailTo` | no | Override recipient (default `REPORT_EMAIL_TO`) |

**202 Accepted** with `reportId`. Poll status; PDF includes vehicle tech data and tyre analyses.

## `GET /api/vehicles/{vehicleId}/reports/{reportId}`

Status: `pending` → `processing` → `ready` | `failed`.

## `GET /api/vehicles/{vehicleId}/reports/{reportId}/pdf`

Download the generated PDF when ready.

## PDF contents

1. Rodi-branded chrome (yellow / charcoal)
2. Vehicle summary (plate, brand, model, VIN, …)
3. Tyres table (position, size, brand, DOT, completeness)
4. Voice findings + transcript + evidence frames

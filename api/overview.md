# API overview

Base URL (local): `http://localhost:8000`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Liveness |
| POST | `/api/vehicles` | Register vehicle + create tyre stubs |
| GET | `/api/vehicles/{id}` | Get vehicle |
| POST | `/api/tyres/analyze` | Analyze sidewall for a `tyreId` |
| GET | `/api/tyres/{tyreId}` | Get tyre |
| POST | `/api/reports/video` | Walk-around video → Whisper → PDF emailed |
| GET | `/api/reports/{reportId}` | Report status / findings |
| GET | `/api/reports/{reportId}/pdf` | Download PDF |

Interactive OpenAPI: `/docs`

## Conventions

- Multipart uploads use field name `file`.
- JSON uses camelCase aliases (`tyreId`, `aspectRatio`, …).
- No auth in the hackathon build.
- No tyre-id **headers** — pass `tyreId` in the form body for analyze.

# API overview

Base URL (local): `http://localhost:8000`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Liveness |
| POST | `/api/vehicles` | Register vehicle + create tyre stubs |
| GET | `/api/vehicles/{id}` | Get vehicle |
| GET | `/api/vehicles/{id}/tyres` | List tyres for vehicle |
| POST | `/api/vehicles/{id}/tyres/analyze` | Analyze sidewall for a `tyreId` |
| GET | `/api/vehicles/{id}/tyres/{tyreId}` | Get tyre |
| POST | `/api/vehicles/{id}/reports/video` | Walk-around video → Whisper → PDF emailed |
| GET | `/api/vehicles/{id}/reports/{reportId}` | Report status / findings |
| GET | `/api/vehicles/{id}/reports/{reportId}/pdf` | Download PDF |

Interactive OpenAPI: `/docs`

Product **operator UI is not available yet** — reserved docs: [ui/README.md](../ui/README.md).

## Conventions

- Multipart uploads use field name `file`.
- JSON uses camelCase aliases (`tyreId`, `aspectRatio`, …).
- Tyres and reports are always nested under a **vehicle** (`/api/vehicles/{id}/tyres/...`, `.../reports/...`).
- No auth in the hackathon build.
- No tyre-id **headers** — pass `tyreId` in the form body for analyze.

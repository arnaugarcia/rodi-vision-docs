# API overview

Base URL (local): `http://localhost:8000`  
Production: `http://93.189.91.223`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Liveness |
| POST | `/api/vehicles` | Register vehicle + create tyre stubs |
| GET | `/api/vehicles` | List vehicles (+ `hasReport` / `reportGenerated` / `reportStatus`) |
| GET | `/api/vehicles/{id}` | Get vehicle |
| DELETE | `/api/vehicles/{id}` | Delete vehicle + tyres + reports |
| GET | `/api/vehicles/{id}/tyres` | List tyres for vehicle |
| POST | `/api/vehicles/{id}/tyres/analyze` | Analyze sidewall for a `tyreId` |
| GET | `/api/vehicles/{id}/tyres/{tyreId}` | Get tyre |
| GET | `/api/vehicles/{id}/reports` | List reports for vehicle |
| POST | `/api/vehicles/{id}/reports/video` | Upload video (`generateReport=false` = analyze only) |
| POST | `/api/vehicles/{id}/reports/{reportId}` | Build PDF + email when `canGenerateReport` |
| GET | `/api/vehicles/{id}/reports/{reportId}` | Status (`canGenerateReport`, `videoUrl`, …) |
| GET | `/api/vehicles/{id}/reports/{reportId}/pdf` | Download PDF |
| GET | `/api/vehicles/{id}/reports/{reportId}/video` | Play inspection / 360 video |

Interactive OpenAPI: `/docs`

Operator UI: [ui/README.md](../ui/README.md) · live cloud: [deploy.md](../deploy.md).

## Conventions

- Multipart uploads use field name `file`.
- JSON uses camelCase aliases (`tyreId`, `aspectRatio`, `canGenerateReport`, …).
- Tyres and reports are always nested under a **vehicle** (`/api/vehicles/{id}/tyres/...`, `.../reports/...`).
- No auth in the hackathon build.
- No tyre-id **headers** — pass `tyreId` in the form body for analyze.
- Report readiness for PDF is exposed on the existing GET as `canGenerateReport` (no extra check endpoint).

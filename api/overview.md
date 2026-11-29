# API overview

Current API version: **0.7.6** (see OpenAPI `info.version` / `/docs`).

| Environment | Base URL |
|-------------|----------|
| Local | `http://localhost:8000` |
| VPS (HTTP) | `http://93.189.91.223` |
| Cloudflare Tunnel (HTTPS) | `https://web-seminar-controller-polyester.trycloudflare.com` |

Interactive OpenAPI: `{base}/docs` · raw: `{base}/openapi.json` · health: `GET /api/health` → `{"status":"ok"}`.

Live topology: [deploy.md](../deploy.md). Operator UI: [ui/README.md](../ui/README.md).

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Liveness |
| POST | `/api/vehicles` | Register vehicle + create 4 tyre stubs |
| GET | `/api/vehicles` | List vehicles (newest first; report filters) |
| GET | `/api/vehicles/{id}` | Get vehicle + latest report summary |
| DELETE | `/api/vehicles/{id}` | Delete vehicle + tyres + reports (+ local media) |
| GET | `/api/vehicles/{id}/tyres` | List tyres for vehicle |
| POST | `/api/vehicles/{id}/tyres/analyze` | Analyze sidewall (`tyreId` + `file`) |
| GET | `/api/vehicles/{id}/tyres/{tyreId}` | Get one tyre |
| GET | `/api/vehicles/{id}/reports` | List reports for vehicle |
| POST | `/api/vehicles/{id}/reports/video` | Upload video → **analyze only** |
| GET | `/api/vehicles/{id}/reports/{reportId}` | Report status / findings / `canGenerateReport` |
| POST | `/api/vehicles/{id}/reports/{reportId}` | Build PDF + email |
| GET | `/api/vehicles/{id}/reports/{reportId}/pdf` | Download PDF |
| GET | `/api/vehicles/{id}/reports/{reportId}/video` | Play / redirect 360 video |

Detail pages: [vehicles.md](vehicles.md) · [tyres.md](tyres.md) · [reports.md](reports.md).

## Conventions

- Multipart uploads use field name **`file`**.
- JSON uses **camelCase** aliases (`tyreId`, `aspectRatio`, `canGenerateReport`, `latestReport`, …).
- Tyres and reports are always nested under a **vehicle**.
- No auth in the hackathon build.
- Named OpenAPI request schemas: `RegisterVehicleRequest`, `AnalyzeTyreRequest`, `CreateVideoReportRequest`, `GenerateReportRequest` (no `Body_*` names).
- Report readiness for PDF is on GET status as **`canGenerateReport`** (no separate check endpoint).
- Video upload never generates the PDF in the same job — always analyze first, then `POST …/reports/{reportId}`.

## Main response schemas

| Schema | Used by |
|--------|---------|
| `VehicleDto` / `VehicleTireSlotDto` | Nested `vehicle` on register / list / get |
| `VehicleRecordResponse` | List / get vehicle (+ `hasReport`, `latestReport`, …) |
| `VehicleReportSummaryDto` | `latestReport` on vehicle rows |
| `AnalyzeResponse` / `TyreRecordResponse` | Tyre analyze / get |
| `ReportAcceptedResponse` | `202` on video upload and PDF generate |
| `ReportStatusResponse` | Report GET / list |

## Typical inspection sequence (API)

```text
POST /api/vehicles
POST /api/vehicles/{id}/tyres/analyze   (×N per tyre until missing=[])
POST /api/vehicles/{id}/reports/video   → 202 reportId
GET  /api/vehicles/{id}/reports/{id}    until canGenerateReport / analyzed
POST /api/vehicles/{id}/reports/{id}    → PDF + email
GET  …/pdf · …/video
```

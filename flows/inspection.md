# Inspection flow

API-first operator path. Product UI is **not shipped yet** — see [ui/README.md](../ui/README.md).

```mermaid
flowchart LR
  A[Capture plate photo] --> B["POST /api/vehicles"]
  B --> C[Read vehicle.tires tyreIds]
  C --> D["GET /api/vehicles/id/tyres"]
  D --> E[Capture sidewall per tyreId]
  E --> F["POST /api/vehicles/id/tyres/analyze"]
  F -->|missing not empty| E
  F -->|complete| G[Next wheel]
  G --> H["POST .../reports/video generateReport=false"]
  H --> I["Poll GET .../reports/reportId"]
  I -->|canGenerateReport| J["POST .../reports/reportId/generate"]
  J --> K["Poll until ready"]
  K --> L["GET .../pdf and .../video"]
```

## Steps

1. **Register vehicle** — plate photo (or typed plate) → `POST /api/vehicles` → `id` + four `tyreId`s.
2. **List / inspect tyres** — `GET /api/vehicles/{id}/tyres` or use `vehicle.tires[]`.
3. **Analyze each sidewall** — `POST /api/vehicles/{id}/tyres/analyze` with form `tyreId` + `file` until `missing` is `[]` (HTTP 200). Optional: `GET /api/vehicles/{id}/tyres/{tyreId}`.
4. **Upload walk-around / 360 video (analyze only)** —  
   `POST /api/vehicles/{id}/reports/video` with `file` + `generateReport=false` → `202` + `reportId`.
5. **Poll until analyzable for PDF** — `GET /api/vehicles/{id}/reports/{reportId}` until `status=analyzed` and `canGenerateReport=true` (same GET — no extra endpoint).
6. **Generate PDF + email** — `POST /api/vehicles/{id}/reports/{reportId}/generate`.
7. **Download / play** — when `status=ready`: `…/pdf` and `…/video`.

### One-shot alternative

Omit `generateReport` (defaults to `true`) on `POST .../reports/video` to run analyze + PDF + email in one job (previous behaviour). Still poll GET until `ready`.

## UI placeholder

The phone-guided screens for these steps live under [ui/README.md](ui/README.md) once the frontend exists. Until then, use Swagger at `/docs` or scripted `curl`.

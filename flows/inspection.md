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
  G --> H["POST /api/vehicles/id/reports/video"]
  H --> I["Poll GET .../reports/reportId"]
  I --> J["GET .../reports/reportId/pdf"]
```

## Steps

1. **Register vehicle** — plate photo (or typed plate) → `POST /api/vehicles` → `id` + four `tyreId`s.
2. **List / inspect tyres** — `GET /api/vehicles/{id}/tyres` or use `vehicle.tires[]`.
3. **Analyze each sidewall** — `POST /api/vehicles/{id}/tyres/analyze` with form `tyreId` + `file` until `missing` is `[]` (HTTP 200). Optional: `GET /api/vehicles/{id}/tyres/{tyreId}`.
4. **Walk-around report** — `POST /api/vehicles/{id}/reports/video` with the video file → `202` + `reportId`.
5. **Poll & download** — `GET /api/vehicles/{id}/reports/{reportId}` until `ready`, then `…/pdf` (also emailed when SMTP is configured).

## UI placeholder

The phone-guided screens for these steps live under [ui/README.md](../ui/README.md) once the frontend exists. Until then, use Swagger at `/docs` or scripted `curl`.

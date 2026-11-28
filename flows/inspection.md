# Inspection flow

End-to-end path used by the **Expo operator UI** against the **cloud API**. API-only clients can follow the same HTTP steps via Swagger.

```mermaid
flowchart LR
  A[UI: matrícula OCR] --> B["POST /api/vehicles"]
  B --> C[UI: record 360 video]
  C --> D[UI: sidewall ×4]
  D --> E["POST /api/vehicles/id/tyres/analyze"]
  E -->|missing not empty| D
  E -->|complete| F[UI: email]
  F --> G["POST .../reports/video"]
  G --> H["Poll GET .../reports/reportId"]
  H -->|ready| I[PDF emailed + R2 video URL]
```

## UI steps (product)

| Step | Screen | Client work | API |
|------|--------|-------------|-----|
| 1 | `/informe/matricula` | On-device plate OCR | `POST /api/vehicles` |
| 2 | `/informe/danos` | Record walk-around / 360 | (local only) |
| 3 | `/informe/flancos` | Compress + upload each sidewall | `POST …/tyres/analyze` |
| 4 | `/informe/envio` | Compress video, set email, poll | `POST …/reports/video` + `GET …/reports/{id}` |

Details and env: [ui/README.md](../ui/README.md). Cloud hosts: [deploy.md](../deploy.md).

## API steps (contract)

1. **Register vehicle** — plate photo (or typed plate) → `POST /api/vehicles` → `id` + four `tyreId`s.
2. **List / inspect tyres** — `GET /api/vehicles/{id}/tyres` or use `vehicle.tires[]`.
3. **Analyze each sidewall** — `POST /api/vehicles/{id}/tyres/analyze` with form `tyreId` + `file` until `missing` is `[]` (HTTP 200). Optional: `GET /api/vehicles/{id}/tyres/{tyreId}`.
4. **Upload walk-around / 360 video** —  
   - **UI default (one-shot):** `POST …/reports/video` with `file` + `emailTo` (`generateReport` defaults to `true`) → analyze + PDF + email.  
   - **Deferred:** pass `generateReport=false`, then `POST …/reports/{reportId}` when `canGenerateReport=true`.
5. **Poll** — `GET /api/vehicles/{id}/reports/{reportId}` until `status=ready` (or `failed`).
6. **Download / play** — `…/pdf` and `…/video` (or the R2 `videoUrl` on the status payload / PDF).

### One-shot vs deferred

| Mode | Upload | PDF + email |
|------|--------|-------------|
| One-shot (UI today) | `generateReport=true` (default) | Same job |
| Deferred | `generateReport=false` → `analyzed` | `POST …/reports/{reportId}` later |

## Capture adapters

- **Phone** — camera + mic; orbit yaw for 360 guidance.
- **Ray-Ban Meta** — optional; selected when connected and the capture kind is supported (`selectCaptureAdapter`).

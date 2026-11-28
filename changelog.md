# Changelog

## 0.6.1

- Deferred reports: `POST .../reports/video` accepts `generateReport=false` → status `analyzed`.
- `POST .../reports/{reportId}/generate` builds PDF + email later.
- `GET .../reports/{reportId}` exposes `canGenerateReport`, `videoUploaded`, `videoUrl`.
- `GET .../reports/{reportId}/video` for external 360 / walk-around playback.
- Optional S3/R2 upload via `S3_*` / `PUBLIC_BASE_URL` env.

## 0.6.0

- Tyres nested under vehicles: `/api/vehicles/{id}/tyres`, `/analyze`, `/{tyreId}`.
- Removed standalone `/api/tyres/*`.

## Docs

- Added [ui/README.md](ui/README.md) placeholder for the future operator UI (screens + wireframe stubs).
- Inspection flow + setup updated for vehicle-scoped reports and VPS deploy notes.

## 0.5.0

- Reports nested under vehicles: `/api/vehicles/{id}/reports/...` (vehicle required).
- PDF includes vehicle tech data + tyre analyses.
- `GET /api/vehicles/{id}/tyres` lists all tyres for a vehicle.

## 0.4.0

- `POST /api/reports/video` — Whisper transcription, defect/km extraction, frame capture, PDF, email.
- `GET /api/reports/{id}` and `GET /api/reports/{id}/pdf`.
- Structured server logs (`rodi.reports.*`, `LOG_LEVEL`).
- Docker image moved to `python:3.12-slim` + `ffmpeg`.

## 0.3.0

- Hexagonal + DDD modules for vehicles and tyres.
- Full APIVehiculo-shaped vehicle payload (cached HTTP or mock).
- Vehicle register always creates four tyre stubs with `tyreId`s.
- Tyre analyze uses form `tyreId` (no `X-Tyre-Scan-Id` / `X-Tyre-Id` headers).
- `GET /api/tyres/{tyreId}`.
- Docs moved to this repository.

## 0.2.0

- Initial Gemini tyre analyze + vehicle register stub/mock.

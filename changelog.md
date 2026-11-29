# Changelog

## 0.7.7

- Report email uses a Rodi-branded HTML template aligned with the PDF (yellow/charcoal chrome, summary chips, findings table, transcript card) plus plain-text fallback; PDF still attached via Resend/SMTP.
- Docs: [api/reports.md](api/reports.md#email-generate-step), architecture + inspection flow updated.

## 0.7.6

- `POST …/reports/video` is always analyze-only. Removed the `generateReport` form field and response property; PDF + email stay on `POST …/reports/{reportId}`.
- Backend docs refreshed against live OpenAPI: full `VehicleDto` field list, report filters, `canGenerateReport` rules, email/R2 notes, env tables synced with `.env.example`.


## 0.7.5

- Vehicle list/get include `hasReport`, `reportGenerated`, `reportCount`, `latestReport`.
- `GET /api/vehicles` filters: `hasReport`, `reportGenerated`, `reportStatus` (incl. `none`).
- `GET /api/vehicles/{id}/reports` lists all reports for a vehicle.

## 0.7.4

- `DELETE /api/vehicles/{id}` — remove vehicle, tyre stubs, and reports (local media cleaned; R2 left intact).

## 0.7.3

- Typed vehicle responses: OpenAPI `VehicleDto` + `VehicleTireSlotDto` (all APIVehiculo fields + tyre stubs) instead of a free-form object.

## 0.7.2

- `GET /api/vehicles` — list all registered vehicles (newest first, with tyre stubs).

## Docs — UI flow fidelity

- [flows/inspection.md](flows/inspection.md) rewritten from the Expo app: matrícula → daños (local 360) → flancos (multi-shot analyze) → envío (upload analyze → generate PDF).
- Documents on-device OCR + placeholder register image, Ray-Ban vs phone capture, tyre slot map.
- [ui/README.md](ui/README.md) aligned with the same behaviour.

## 0.7.1

- Named multipart request DTOs: `RegisterVehicleRequest`, `AnalyzeTyreRequest`, `CreateVideoReportRequest`, `GenerateReportRequest` (no more `Body_*` schema names).
- Deferred PDF: `POST /api/vehicles/{id}/reports/{reportId}` (removed `/generate` suffix). Same path as GET status.

## 0.7.0 — UI + cloud

- Operator UI shipped: [arnaugarcia/rodi-vision-ui](https://github.com/arnaugarcia/rodi-vision-ui) (Expo 58, hexagonal Inspection + Capture).
- Docs: full [ui/README.md](ui/README.md), [deploy.md](deploy.md) — stack **live** on Clouding VPS + Cloudflare Tunnel + R2.
- Default UI API base: `https://web-seminar-controller-polyester.trycloudflare.com`.
- R2 public videos: `https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev` (`S3_PUBLIC_BASE_URL`); local video deleted after successful cloud upload.

## 0.6.1

- Deferred reports: `POST .../reports/video` accepts `generateReport=false` → status `analyzed`.
- `POST .../reports/{reportId}` builds PDF + email later.
- `GET .../reports/{reportId}` exposes `canGenerateReport`, `videoUploaded`, `videoUrl`.
- `GET .../reports/{reportId}/video` for external 360 / walk-around playback.
- Optional S3/R2 upload via `S3_*` / `PUBLIC_BASE_URL` env.

## 0.6.0

- Tyres nested under vehicles: `/api/vehicles/{id}/tyres`, `/analyze`, `/{tyreId}`.
- Removed standalone `/api/tyres/*`.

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

# Architecture

Hexagonal (ports & adapters) + lightweight DDD on **both** API and UI. FastAPI / Expo Router screens are **driving adapters** only.

## System

```
UI (Expo) ──HTTPS──► Cloudflare Tunnel ──► API (FastAPI on VPS)
                                              │
                                              ├─ SQLite (vehicles, tyres, reports, cache)
                                              ├─ Whisper + Gemini + ReportLab + Resend
                                              └─ S3 API ──► Cloudflare R2 (360 videos)
```

Live hosts and URLs: [deploy.md](deploy.md). UI internals: [ui/README.md](ui/README.md).  
Operator sequence: [flows/inspection.md](flows/inspection.md) — matrícula → 360 local → flancos analyze → envío (upload analyze → generate PDF).

## API bounded contexts

```
app/modules/vehicles/
  domain/        # Vehicle, Plate, VehicleTireSlot
  application/   # RegisterVehicle, GetVehicle, ListVehicles, DeleteVehicle
  ports/         # PlateOcrPort, VehicleLookupPort, VehicleRepository
  adapters/      # Gemini/Tesseract OCR, APIVehiculo/mock (+ cache), SQLite
  api/           # router + DTOs (VehicleDto, VehicleRecordResponse, …)

app/modules/tyres/
  domain/        # Tyre, TyrePosition, TyreAnalysis, merge/missing
  application/   # AnalyzeTyre, GetTyre
  ports/         # TyreVisionPort, TyreRepository
  adapters/      # Gemini/Tesseract vision, SQLite
  api/           # router + DTOs

app/modules/reports/
  domain/        # InspectionReport, Finding, TranscriptSegment, statuses
  application/   # ProcessVideoReport.analyze / .generate (+ can_generate_report)
  ports/         # Transcription, Extraction, Frames, Pdf, Email, Repo, VideoStorage
  adapters/      # faster-whisper, Gemini/heuristic, ffmpeg, reportlab, Resend/SMTP, SQLite, S3/R2
  api/           # router + DTOs
```

## UI bounded contexts

```
src/inspection/   # plate OCR → register → sidewall analyze → walk-around report
src/capture/      # CapturePort: phone camera vs Ray-Ban Meta
src/app/          # Expo Router screens (/ → matricula → danos → flancos → envio)
src/state/        # InformeProvider job state across steps
```

Composition root: `createInspectionServices()` → `OpenApiInspectionGateway` (generated OpenAPI client).

UI timing vs API: register + tyre analyze run mid-flow; on **Envío** the client uploads video (`POST …/reports/video` = analyze only), waits for `canGenerateReport`, then `POST …/reports/{id}` for PDF + email.

## Aggregates (API)

- **Vehicle** — id, plate, tech attrs (APIVehiculo-shaped), image path; joins tyre stubs into `tires[]`.
- **Tyre** — tyreId, vehicleId, position (`FRONT_LEFT`…), analysis state, timestamps.
- **InspectionReport** — video walk-around: transcript, findings (+ frames), PDF, email status, optional cloud `videoUrl`.

## Key policies

1. On vehicle register, **always** create four tyre stubs (even if plate API returns no tires).
2. Plate lookup is cached in SQLite (`lookup_cache`) in front of mock/http adapters.
3. Tyre analyze merges into an existing stub by **form `tyreId`** (no headers).
4. APIVehiculo homologated size catalogs are **not** returned on the public vehicle payload.
5. `POST …/reports/video` is **always analyze-only**; PDF + email are a separate `POST …/reports/{reportId}`.
6. When R2 is configured (`VIDEO_STORAGE=auto|s3`), upload the walk-around video, put the public URL in the PDF/email, then **delete the local file** after a successful upload.
7. Media prune runs on a timer (videos + plate images) to keep the small VPS disk usable; video uploads capped at 40 MB.

## Persistence

Single SQLite file (`rodi.db` under `RODI_DATA_DIR`):

- `vehicles`
- `tyres` — unique `(vehicle_id, position)`
- `lookup_cache`
- `reports` — video inspection jobs + PDF paths + extras (`videoStorage`, cloud URL)

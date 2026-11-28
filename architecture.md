# Architecture

Hexagonal (ports & adapters) + lightweight DDD. FastAPI routers are **driving adapters** only.

## Bounded contexts

```
app/modules/vehicles/
  domain/        # Vehicle, Plate, VehicleTireSlot
  application/   # RegisterVehicle, GetVehicle
  ports/         # PlateOcrPort, VehicleLookupPort, VehicleRepository
  adapters/      # Gemini/Tesseract OCR, APIVehiculo/mock (+ cache), SQLite
  api/           # router + DTOs

app/modules/tyres/
  domain/        # Tyre, TyrePosition, TyreAnalysis, merge/missing
  application/   # AnalyzeTyre, GetTyre
  ports/         # TyreVisionPort, TyreRepository
  adapters/      # Gemini/Tesseract vision, SQLite
  api/           # router + DTOs

app/modules/reports/
  domain/        # InspectionReport, Finding, TranscriptSegment
  application/   # ProcessVideoReport
  ports/         # Transcription, Extraction, Frames, Pdf, Email, Repo
  adapters/      # faster-whisper, Gemini/heuristic, ffmpeg, reportlab, SMTP, SQLite
  api/           # router + DTOs
```

## Aggregates

- **Vehicle** — id, plate, tech attrs (APIVehiculo-shaped), image path; joins tyre stubs into `tires[]`.
- **Tyre** — tyreId, vehicleId, position (`FRONT_LEFT`…), analysis state, timestamps.
- **InspectionReport** — video walk-around: transcript, findings (+ frames), PDF, email status.

## Key policies

1. On vehicle register, **always** create four tyre stubs (even if plate API returns no tires).
2. Plate lookup is cached in SQLite (`lookup_cache`) in front of mock/http adapters.
3. Tyre analyze merges into an existing stub by **form `tyreId`** (no headers).
4. APIVehiculo homologated size catalogs are **not** returned on the public vehicle payload.

## Persistence

Single SQLite file (`rodi.db` under `RODI_DATA_DIR`):

- `vehicles`
- `tyres` — unique `(vehicle_id, position)`
- `lookup_cache`
- `reports` — video inspection jobs + PDF paths

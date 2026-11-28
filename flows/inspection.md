# Inspection flow

This is the **operator path as implemented in the Expo app**
([rodi-vision-ui](https://github.com/arnaugarcia/rodi-vision-ui)), talking to the
[cloud API](../deploy.md).

Important: the **UI order is not the same as a typical API cookbook**.
The app records the 360 video **before** sidewall photos, and only uploads the
video at the last step (with email). Tyre analyze calls happen in step 3.

```mermaid
flowchart TD
  H[Home · Iniciar informe] --> M[1 · Matrícula]
  M -->|on-device OCR + confirm plate| R["POST /api/vehicles"]
  R --> D[2 · Daños · record 360 locally]
  D -->|confirm video| F[3 · Flancos · map]
  F -->|pick tyre + photo| A["POST …/tyres/analyze"]
  A -->|missing ≠ ∅| F
  A -->|complete · next tyre| F
  F -->|4/4 complete| E[4 · Envío · client email]
  E -->|compress video| V["POST …/reports/video\nemailTo · generateReport=true"]
  V --> P["Poll GET …/reports/{id}"]
  P -->|ready| S[Success · PDF emailed · R2 video]
  P -->|failed / timeout| E
```

---

## Product steps (Expo)

| # | Route | Screen | What the operator does | Backend |
|---|-------|--------|------------------------|---------|
| — | `/` | Home | Sees 4-step timeline; **Iniciar informe** resets job state | — |
| 1 | `/informe/matricula` | Matrícula | Photo (phone or Ray-Ban) → on-device OCR → edit/confirm plate | `RecognizePlate` local; then `POST /api/vehicles` |
| 2 | `/informe/danos` | Daños | Record walk-around / 360 (gyro orbit on phone, or Ray-Ban stream) → review → confirm | **Local only** (`damageVideoUri` in memory) |
| 3 | `/informe/flancos` | Flancos | Car diagram → open each tyre → photo(s) until size fields complete | Compress image → `POST …/tyres/analyze` per shot |
| 4 | `/informe/envio` | Envío | Enter client email → **Enviar informe** | Compress video → `POST …/reports/video` + poll `GET …/reports/{id}` |

Shared job state lives in `src/state/informe.tsx` (`vehicle`, `tyreIds`, `plateUri`, `damageVideoUri`, `tirePhotos`, `tireAnalyses`).

Screen / architecture detail: [ui/README.md](../ui/README.md).

---

## Step-by-step (app behaviour)

### 0 · Home

- Shows Rodi brand, Ray-Ban connection flag, and the four steps.
- **Iniciar informe** → `reset()` then `router.push('/informe/matricula')`.

### 1 · Matrícula

1. Capture a plate photo (`CapturePort`: phone camera or Ray-Ban).
2. Run **on-device OCR** (`expo-text-extractor` via `RecognizePlate`). Operator can edit the draft.
3. On confirm (`isPlausiblePlate`): call `RegisterVehicle` →  
   `POST /api/vehicles` with form `plate` + a **placeholder** image file  
   (the real plate photo is **not** uploaded; it is kept as `plateUri` for the UI summary only).
4. Store `vehicle` + map API positions → UI slots (`dd/di/td/ti` ↔ `FRONT_RIGHT` / `FRONT_LEFT` / …).
5. Navigate to **Daños**.

Voice prompt (Ray-Ban / TTS): *Paso 1. Matrícula…*

### 2 · Daños (360 video)

1. Record video locally (phone: orbit yaw guide ≈ 40 s target, hard max **90 s**; Ray-Ban: DAT stream + short-press start/stop).
2. Review clip (`VideoReview`); confirm stores `damageVideoUri` and goes to **Flancos**.
3. **No API call** in this step — upload is deferred to Envío.

Voice prompt: *Paso 2. Daños. Graba un vídeo rodeando el vehículo…*

### 3 · Flancos

1. Top-down car diagram; operator picks a tyre (`DD`, `DI`, `TD`, `TI`).
2. Capture sidewall photo → compress →  
   `POST /api/vehicles/{id}/tyres/analyze` with form `tyreId` + `file`.
3. If analysis is **incomplete** (`missing` not empty / HTTP 202 semantics): stay on the **same** tyre and ask for another photo.
4. If **complete**: mark slot done and auto-advance to the next unfinished tyre.
5. **Continuar** enabled only when all four analyses are complete (`tiresComplete`).

Voice prompts: map overview + per-tyre flanco prompts.

### 4 · Envío

1. Require a valid client email + registered `vehicle.id` + `damageVideoUri`.
2. **Enviar informe** → `SubmitWalkaroundReport`:
   - compress video (UI soft cap 50 MB; API hard cap 40 MB);
   - `POST /api/vehicles/{id}/reports/video` with `file` + `emailTo`  
     (**does not** send `generateReport=false` → API default **`true`** = one-shot analyze + PDF + email);
   - poll `GET …/reports/{reportId}` every ~2 s until `ready` / `failed` or ~3 min timeout.
3. Success screen shows recipient, vehicle summary, findings count.
4. **Terminar sin enviar** resets state and returns home without calling the API.

While waiting, UI labels: *En cola…* / *Procesando vídeo e informe…* / *Informe listo*.

PDF is emailed by **Resend** on the API. When R2 is configured, the 360 file is uploaded to
`https://pub-….r2.dev/…`, linked from the PDF, and removed from the VPS disk after upload.

---

## Capture adapters

| Source | When | Matrícula / Flancos | Daños |
|--------|------|---------------------|-------|
| **Phone** (default) | Always available | `CameraView` photo | `CameraView` video + `useOrbitYaw` |
| **Ray-Ban Meta** | Bluetooth DAT connected + kind supported | Glasses shutter photo | Stream preview + glasses start/stop |

Selection: `selectCaptureAdapter({ preferred, kind, phone, rayban })`.  
TTS step guides run via `useStepVoiceGuide` when appropriate.

---

## API contract (for non-UI clients)

Same HTTP surface; order can differ. Deferred PDF is supported by the API but **not used by the current UI**.

| Step | Method | Path | Notes |
|------|--------|------|--------|
| Register | `POST` | `/api/vehicles` | `file` + optional `plate` |
| Analyze sidewall | `POST` | `/api/vehicles/{id}/tyres/analyze` | `tyreId` + `file`; repeat until complete |
| Upload + PDF (UI) | `POST` | `/api/vehicles/{id}/reports/video` | `file` + `emailTo`; `generateReport` defaults `true` |
| Status | `GET` | `/api/vehicles/{id}/reports/{reportId}` | Poll until `ready` / `failed` |
| Deferred PDF (API-only) | `POST` | `/api/vehicles/{id}/reports/{reportId}` | After `generateReport=false` → `canGenerateReport` |
| PDF / video | `GET` | `…/pdf` · `…/video` | Video may redirect to R2 |

### One-shot vs deferred

| Mode | Who uses it | Upload | PDF + email |
|------|-------------|--------|-------------|
| **One-shot** | **Expo UI today** | `generateReport=true` (omit field) | Same background job |
| **Deferred** | API / future UI | `generateReport=false` → `analyzed` | Later `POST …/reports/{reportId}` |

---

## Tyre slot mapping (UI ↔ API)

| UI id | Label | API `position` |
|-------|-------|----------------|
| `dd` | Delantero derecho | `FRONT_RIGHT` |
| `di` | Delantero izquierdo | `FRONT_LEFT` |
| `td` | Trasero derecho | `REAR_RIGHT` |
| `ti` | Trasero izquierdo | `REAR_LEFT` |

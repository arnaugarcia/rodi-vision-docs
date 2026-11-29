# Operator UI

**Repo:** [arnaugarcia/rodi-vision-ui](https://github.com/arnaugarcia/rodi-vision-ui)  
**Stack:** Expo SDK 58 · React Native · Expo Router · TypeScript  
**Status:** HackEPS — phone-first guided inspection; optional Ray-Ban Meta; workshop reception UI.

The UI talks to the **live cloud API** by default (Cloudflare Tunnel → Clouding VPS). See [Cloud deployment](../deploy.md).

End-to-end behaviour (order, when each API is called): **[flows/inspection.md](../flows/inspection.md)**.

---

## Product surfaces

### Inspection (4 steps)

UI order: **matrícula → daños (360) → flancos → envío**.  
The 360 video is recorded in step 2 and **uploaded in step 4** as **analyze-only**, then PDF/email is requested with a separate generate call.

| # | Route | Screen | Operator | API |
|---|-------|--------|----------|-----|
| — | `/` | Home | Brand + timeline; edge-swipe menu; start resets job | — |
| 1 | `/informe/matricula` | Matrícula | Photo → on-device OCR → edit plate → confirm | local OCR; `POST /api/vehicles` (`plate` + placeholder file) |
| 2 | `/informe/danos` | Daños | Record / review 360 (≤ 90 s) | none (keeps `damageVideoUri`) |
| 3 | `/informe/flancos` | Flancos | Diagram → each tyre → re-shoot if `missing` | compress → `POST …/tyres/analyze` |
| 4 | `/informe/envio` | Envío | Client email → analyze → generate PDF / skip | compress → `POST …/reports/video` → poll analyzed → `POST …/reports/{id}` → poll ready |

Primary device: **phone**. Ray-Ban Meta is optional capture-only (Bluetooth DAT); when connected, capture + copy switch automatically.

### Workshop reception

| Route | Screen | Behaviour |
|-------|--------|-----------|
| `/vehiculos` | Recepcionados | List from `GET /api/vehicles` (demo BMW Z4 mocks if empty/offline); random workshop status badges; tap → detail; **swipe right** to delete (`DELETE /api/vehicles/{id}`) |
| `/vehiculos/[id]` | Detalle | Photo, status, bay, notes; remove from reception |
| `/perfil` | Operario | Demo profile (shift, certifications, counters) |

Home opens the tallermenu with an **edge swipe from the left** (no burger button).

### Voice guide

Step prompts use **ElevenLabs Alma** via `expo-audio` (A2DP to paired glasses). Without `EXPO_PUBLIC_ELEVENLABS_API_KEY`, falls back to `expo-speech`.

---

## Architecture (UI)

```
src/
  app/                 # Expo Router screens (driving adapters)
  inspection/          # Bounded context: plate → vehicle → tyres → report
    domain/            # models + ports (InspectionGateway, PlateOcr, MediaCompressor)
    application/       # RecognizePlate, RegisterVehicle, AnalyzeSidewall, SubmitWalkaroundReport
    adapters/http/     # OpenAPI-generated client + OpenApiInspectionGateway
    adapters/ocr/      # expo-text-extractor (on-device plate OCR)
    adapters/media/    # image/video compression before upload
    composition/       # createInspectionServices() composition root
  capture/             # CapturePort: phone camera vs Ray-Ban Meta; VoiceGuidePort
  workshop/            # Reception mocks (status, BMW Z4 photos, operator profile)
  components/          # Brand, guides, orbit, car diagram, drawer, swipe-to-delete
  state/informe.tsx    # In-progress job (vehicle, tyreIds, media URIs, analyses)
  steps.ts · tires.ts  # Step copy + DD/DI/TD/TI slot geometry
```

- OpenAPI client: `npm run openapi:sync` (fetches live `/openapi.json`).
- Gateway also exposes `listVehicles` / `deleteVehicle`.
- Uploads use RN-friendly blobs (`rnFile` / Expo FileSystem).
- UI soft upload budget **50 MB**; API video hard cap **40 MB**.
- `patch-package` on postinstall: Meta DAT stream/audio fix; text-extractor; ReactCodegen rnscreens uniquify script.

---

## Local run

```bash
git clone https://github.com/arnaugarcia/rodi-vision-ui.git
cd rodi-vision-ui
npm install
cp .env.example .env   # optional — cloud API is already the default
# Secrets (ElevenLabs, etc.): prefer .env.local (gitignored)
npx expo start
```

Ray-Ban Meta / stream recording / `expo-audio` need a **development or device Release build** (not plain Expo Go):

```bash
npx expo run:ios --device
# or
npx eas-cli@latest build --profile development
```

### Env

| Variable | Default | Purpose |
|----------|---------|---------|
| `EXPO_PUBLIC_API_URL` | `https://web-seminar-controller-polyester.trycloudflare.com` | API base |
| `EXPO_PUBLIC_USE_RN_FETCH` | unset | Force RN fetch for FormData if needed |
| `EXPO_PUBLIC_META_APP_ID` | — | Meta Wearables (optional) |
| `EXPO_PUBLIC_META_CLIENT_TOKEN` | — | Meta DAT token (optional) |
| `EXPO_PUBLIC_ELEVENLABS_API_KEY` | — | Alma TTS for step voice guides |
| `EXPO_PUBLIC_ELEVENLABS_VOICE_ID` | `8gK5gnQBZnJWm1ta8R8X` (Alma) | Override voice |

`EXPO_PUBLIC_*` values are inlined into the JS bundle at build time.

```bash
EXPO_PUBLIC_API_URL=http://<lan-ip>:8000 npx expo start   # local API only
```

### OpenAPI sync

```bash
npm run openapi:sync
```

---

## Screens ↔ behaviour (detail)

1. **Matrícula** — `RecognizePlate` on device; `RegisterVehicle({ plate })` posts a placeholder image so the server skips remote OCR. Real photo stays in `plateUri` for the envío summary thumb.
2. **Daños** — local recording only; phone orbit guide (`useOrbitYaw`); Ray-Ban HEVC stream + PCM mux. Confirm → `setDamageVideoUri` → flancos.
3. **Flancos** — slots from `vehicle.tires[]` mapped to `dd/di/td/ti`. Incomplete analyze keeps the same tyre open for another shot; `Continuar` requires four complete analyses.
4. **Envío** — upload video (API analyze-only) → poll `analyzed` / `canGenerateReport` → `POST …/reports/{id}` for PDF + email → poll `ready`. Optional **Terminar sin enviar**.

PDF email: **Resend** on the API. 360 file: **Cloudflare R2** public URL when configured.

---

## Non-goals

- No auth / multi-tenant workshop login (profile screen is demo data).
- See [flows](../flows/inspection.md) for the deferred upload → generate path.
- No offline-first sync beyond API plate cache + local reception mocks.
- Temporary API HTML harnesses are not the product UX.

# Operator UI

**Repo:** [arnaugarcia/rodi-vision-ui](https://github.com/arnaugarcia/rodi-vision-ui)  
**Stack:** Expo SDK 58 · React Native · Expo Router · TypeScript  
**Status:** shipped for HackEPS — phone-first guided inspection; optional Ray-Ban Meta capture.

The UI talks to the **live cloud API** by default (Cloudflare Tunnel → Clouding VPS). See [Cloud deployment](../deploy.md).

End-to-end behaviour (order, when each API is called): **[flows/inspection.md](../flows/inspection.md)**.

---

## Product flow (4 steps)

UI order: **matrícula → daños (360) → flancos → envío**.  
The 360 video is recorded in step 2 but **uploaded only in step 4** with the client email (one-shot PDF).

| # | Route | Screen | Operator | API |
|---|-------|--------|----------|-----|
| — | `/` | Home | Brand + timeline; start resets job | — |
| 1 | `/informe/matricula` | Matrícula | Photo → on-device OCR → edit plate → confirm | local OCR; `POST /api/vehicles` (`plate` + placeholder file) |
| 2 | `/informe/danos` | Daños | Record / review 360 (≤ 90 s) | none (keeps `damageVideoUri`) |
| 3 | `/informe/flancos` | Flancos | Diagram → each tyre → re-shoot if `missing` | compress → `POST …/tyres/analyze` |
| 4 | `/informe/envio` | Envío | Client email → send / skip | compress → `POST …/reports/video` + poll `GET …/reports/{id}` |

Primary device: **phone**. Ray-Ban Meta is optional capture-only (Bluetooth DAT); when connected, capture + copy switch automatically.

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
  capture/             # CapturePort: phone camera vs Ray-Ban Meta
  components/          # Brand, guides, orbit, car diagram, buttons
  state/informe.tsx    # In-progress job (vehicle, tyreIds, media URIs, analyses)
  steps.ts · tires.ts  # Step copy + DD/DI/TD/TI slot geometry
```

- OpenAPI client: `npm run openapi:sync` (fetches live `/openapi.json`).
- Uploads use RN-friendly blobs (`rnFile` / Expo FileSystem).
- UI soft upload budget **50 MB**; API video hard cap **40 MB**.

---

## Local run

```bash
git clone https://github.com/arnaugarcia/rodi-vision-ui.git
cd rodi-vision-ui
npm install
cp .env.example .env   # optional — cloud API is already the default
npx expo start
```

Ray-Ban Meta / custom native modules need a **development build** (not plain Expo Go):

```bash
npx expo run:ios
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
2. **Daños** — local recording only; phone orbit guide (`useOrbitYaw`); Ray-Ban stream preview. Confirm → `setDamageVideoUri` → flancos.
3. **Flancos** — slots from `vehicle.tires[]` mapped to `dd/di/td/ti`. Incomplete analyze keeps the same tyre open for another shot; `Continuar` requires four complete analyses.
4. **Envío** — `SubmitWalkaroundReport` does **not** pass `generateReport=false`, so the API runs the **full** Whisper → PDF → email job. Poll ~2 s / timeout ~180 s. Optional **Terminar sin enviar**.

PDF email: **Resend** on the API. 360 file: **Cloudflare R2** public URL when configured.

---

## Non-goals

- No auth / multi-tenant workshop login.
- No deferred `POST …/reports/{id}` generate path in the UI (API supports it; see [flows](../flows/inspection.md)).
- No offline-first sync beyond API plate cache.
- Temporary API HTML harnesses are not the product UX.

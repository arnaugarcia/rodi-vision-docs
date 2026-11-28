# Operator UI

**Repo:** [arnaugarcia/rodi-vision-ui](https://github.com/arnaugarcia/rodi-vision-ui)  
**Stack:** Expo SDK 58 · React Native · Expo Router · TypeScript  
**Status:** shipped for HackEPS — phone-first guided inspection; optional Ray-Ban Meta capture.

The UI talks to the **live cloud API** by default (Cloudflare Tunnel → Clouding VPS). See [Cloud deployment](../deploy.md).

---

## Product flow (4 steps)

| # | Route | Screen | What it does | API |
|---|-------|--------|--------------|-----|
| — | `/` | Home | Brand + step timeline; start job | — |
| 1 | `/informe/matricula` | Matrícula | Camera / Ray-Ban plate photo → on-device OCR → register | local OCR + `POST /api/vehicles` |
| 2 | `/informe/danos` | Daños | Record 360° walk-around (phone gyro guide or Ray-Ban video) | stored locally until envío |
| 3 | `/informe/flancos` | Flancos | Four sidewall photos → compress → analyze each stub | `POST /api/vehicles/{id}/tyres/analyze` |
| 4 | `/informe/envio` | Envío | Client email → compress video → upload → poll until ready | `POST …/reports/video` + poll `GET …/reports/{id}` |

Primary device: **phone**. Ray-Ban Meta is optional capture-only (Bluetooth DAT SDK); if connected, copy and capture adapters switch automatically.

---

## Architecture (UI)

Hexagonal layout mirrors the API:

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
  components/          # Brand, guides, buttons
  state/informe.tsx    # In-progress job state (vehicleId, media URIs, email)
```

- OpenAPI client is generated from the live cloud OpenAPI (`npm run openapi:sync`).
- Uploads use React Native-friendly file blobs (`rnFile` / Expo FileSystem).
- Hard upload budget in UI: **50 MB** (`mediaLimits.ts`); API default video cap is **40 MB**.

---

## Local run

```bash
git clone https://github.com/arnaugarcia/rodi-vision-ui.git
cd rodi-vision-ui
npm install
cp .env.example .env   # optional — cloud API is already the default
npx expo start
```

Use a **development build** (not plain Expo Go) when exercising Ray-Ban Meta or other custom native modules:

```bash
npx expo run:ios
# or
npx eas-cli@latest build --profile development
```

### Env

| Variable | Default | Purpose |
|----------|---------|---------|
| `EXPO_PUBLIC_API_URL` | `https://web-seminar-controller-polyester.trycloudflare.com` | Rodi Vision API base (HTTPS tunnel) |
| `EXPO_PUBLIC_USE_RN_FETCH` | unset | Force RN fetch for FormData if needed |
| `EXPO_PUBLIC_META_APP_ID` | — | Meta Wearables Developer Center |
| `EXPO_PUBLIC_META_CLIENT_TOKEN` | — | Meta DAT client token |

Point at a local API only when developing offline:

```bash
EXPO_PUBLIC_API_URL=http://<lan-ip>:8000 npx expo start
```

Phone camera and plate capture need a device or simulator with camera; HTTPS to the API is required for real-device camera flows over the network (hence the Cloudflare Tunnel).

### OpenAPI sync

```bash
npm run openapi:sync   # fetch cloud /openapi.json → regenerate src/inspection/adapters/http/generated
```

---

## Screens ↔ API detail

1. **Matrícula** — `RecognizePlate` (on-device) then `RegisterVehicle` with typed/OCR plate. API still receives a placeholder image when `plate` is set (server skips remote OCR).
2. **Daños** — records video only; no upload yet. Orbit yaw (`expo-sensors`) guides a full lap when using the phone.
3. **Flancos** — for each of 4 tyre slots from `vehicle.tires[]`, compress photo and call analyze until `missing` is empty (HTTP 200).
4. **Envío** — `SubmitWalkaroundReport` compresses video, posts with `emailTo`, polls until `ready` / `failed` (default timeout ~3 min).

PDF email is sent by the **API** (Resend). 360 video is stored on **Cloudflare R2** when configured; the PDF links the public `*.r2.dev` URL.

---

## Non-goals

- No auth / multi-tenant workshop login in the hackathon UI.
- No offline-first sync beyond what the API already caches.
- Temporary API HTML harnesses (`/` `/vehicles` `/tyres` on the API host) are **not** the product UX.

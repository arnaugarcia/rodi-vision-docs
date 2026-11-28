# Operator UI (planned)

> **Status:** not implemented yet.  
> This section is reserved for the product UI (phone-first guided inspection).  
> Until then, clients should integrate against the HTTP API (`/docs`) or the temporary API harnesses.

---

## Intent

Guided workshop assistant for Rodi operators:

1. Register / identify the vehicle (plate photo).
2. Capture each tyre sidewall (using `tyreId`s from the vehicle).
3. Optional walk-around video → PDF report emailed when ready.
4. Review findings, kilometers, and tyre completeness on-device.

Primary device: **phone**. Ray-Ban Meta (or similar) may be capture-only later.

---

## Screens (placeholder)

| Screen | Purpose | API it will call |
|--------|---------|------------------|
| _Home / job start_ | Start inspection, pick workshop context | — |
| _Plate capture_ | Camera + optional manual plate | `POST /api/vehicles` |
| _Vehicle summary_ | Brand / model / VIN + tyre slots | `GET /api/vehicles/{id}` |
| _Tyre capture (×4)_ | Sidewall camera, progress from `missing` | `POST /api/vehicles/{id}/tyres/analyze` |
| _Tyre detail_ | Single tyre result | `GET /api/vehicles/{id}/tyres` · `GET /api/vehicles/{id}/tyres/{tyreId}` |
| _Walk-around video_ | Record / upload inspection video | `POST /api/vehicles/{id}/reports/video` |
| _Report status_ | Poll until PDF ready, open / share | `GET …/reports/{reportId}` · `…/pdf` |

<!-- Leave room for wireframes / Figma embeds below -->

### Wireframes

_TBD — drop Figma / screenshots here when the UI work starts._

```
┌─────────────────────────┐
│  RODI  ·  Inspección    │
│─────────────────────────│
│                         │
│   [ plate camera ]      │
│                         │
│   Continuar             │
└─────────────────────────┘
```

```
┌─────────────────────────┐
│  Neumáticos  2 / 4      │
│─────────────────────────│
│  FL  ✓   FR  …          │
│  RL  ·   RR  ·          │
│                         │
│   [ sidewall camera ]   │
└─────────────────────────┘
```

```
┌─────────────────────────┐
│  Informe                │
│─────────────────────────│
│  Estado: processing…    │
│  Hallazgos: —           │
│                         │
│   [ ver PDF ]           │
└─────────────────────────┘
```

---

## Non-goals (for now)

- No auth / multi-tenant workshop login in the hackathon UI.
- No offline-first sync beyond what the API already caches.
- Temporary Swagger + static HTML are **not** the UX contract.

When UI lands, update this page with real routes, screenshots, and deep links — keep API docs as the source of truth for payloads.

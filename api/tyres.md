# Tyres API

Tyre endpoints are **always scoped to a registered vehicle**. Stubs are created on `POST /api/vehicles`; analyze merges successive sidewall photos into the same stub.

## Positions

`FRONT_LEFT` | `FRONT_RIGHT` | `REAR_LEFT` | `REAR_RIGHT` | `SPARE`

Assigned when the vehicle is registered (four stubs by default).

## `GET /api/vehicles/{vehicleId}/tyres`

List all tyre stubs / analyses for the vehicle (`TyreRecordResponse[]`).

| Code | Meaning |
|------|---------|
| 200 | OK |
| 404 | Unknown vehicle |

## `POST /api/vehicles/{vehicleId}/tyres/analyze`

Vision (default Gemini lite) reads the sidewall and merges into the stub identified by `tyreId`.

### Request

`multipart/form-data` — schema **`AnalyzeTyreRequest`**

| Field | Required | Description |
|-------|----------|-------------|
| `file` | yes | Sidewall JPEG/PNG |
| `tyreId` | yes | From `vehicle.tires[].tyreId` (must belong to this vehicle) |

Send the **same** `tyreId` again to merge another photo of that tyre (fills `missing` fields).

### Response `200` (complete) / `202` (partial)

Schema **`AnalyzeResponse`**:

```json
{
  "tyreId": "a1111111-1111-4111-8111-111111111111",
  "position": "FRONT_LEFT",
  "vehicleId": "7dd0f7b2-2b81-4865-a754-e7be8863e405",
  "data": {
    "brand": "Goodyear",
    "model": null,
    "width": 225,
    "aspectRatio": 45,
    "construction": "R",
    "rimDiameter": 17,
    "loadIndex": 91,
    "speedIndex": "H",
    "dot": { "week": 14, "year": 2022 },
    "treadDepth": { "inner": null, "center": null, "outer": null },
    "recommendations": []
  },
  "missing": []
}
```

- **`200`** — analysis considered complete (`missing` empty).
- **`202`** — partial; client should capture another photo of the same tyre.

### `TyreAnalysisDto` (`data`)

| Field | Notes |
|-------|--------|
| `brand`, `model` | |
| `width`, `aspectRatio`, `construction`, `rimDiameter` | Size line |
| `loadIndex`, `speedIndex` | |
| `dot.week`, `dot.year` | DOT code |
| `treadDepth.inner` / `center` / `outer` | Often null from sidewall-only photos |
| `recommendations` | string[] |

### Errors

| Code | Meaning |
|------|---------|
| 400 | Bad/empty image |
| 404 | Unknown vehicle or `tyreId` not on this vehicle |
| 503 | Vision provider unavailable |

### cURL

```bash
curl -X POST http://localhost:8000/api/vehicles/<vehicleId>/tyres/analyze \
  -F "file=@sidewall.jpg" \
  -F "tyreId=<id-from-vehicle.tires>"
```

## `GET /api/vehicles/{vehicleId}/tyres/{tyreId}`

Fetch one tyre record (`TyreRecordResponse`) — same payload as analyze plus `createdAt` / `updatedAt`.

| Code | Meaning |
|------|---------|
| 200 | Found |
| 404 | Unknown vehicle or tyre |

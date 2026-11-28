# Vehicles API

## `GET /api/vehicles`

List every vehicle stored in SQLite, **newest first**. Each item includes typed `vehicle` (`VehicleDto`), tyre stubs, and the **latest report summary**.

### Query

| Param | Type | Meaning |
|-------|------|---------|
| `hasReport` | bool | Only vehicles with / without any report |
| `reportGenerated` | bool | Latest report is `ready` (PDF generated) or not |
| `reportStatus` | string | Latest status: `pending` \| `processing` \| `analyzed` \| `ready` \| `failed`, or `none` (no report) |

### Response `200`

```json
[
  {
    "id": "…",
    "vehicle": { "plate": "9463JNR", "tires": [/* 4 stubs */] },
    "createdAt": "2026-11-28T…",
    "hasReport": true,
    "reportGenerated": true,
    "reportCount": 1,
    "latestReport": {
      "reportId": "…",
      "status": "ready",
      "reportGenerated": true,
      "pdfReady": true,
      "emailSent": true,
      "canGenerateReport": true,
      "videoUploaded": true,
      "videoUrl": "https://pub-….r2.dev/…",
      "kilometers": 123456,
      "findingsCount": 2,
      "emailTo": "cliente@email.com",
      "error": null,
      "createdAt": "…",
      "updatedAt": "…"
    }
  }
]
```

```bash
curl 'http://localhost:8000/api/vehicles?reportGenerated=false'
curl 'http://localhost:8000/api/vehicles?reportStatus=ready'
curl 'http://localhost:8000/api/vehicles?hasReport=false'
```

## `POST /api/vehicles`

Register a vehicle from a plate photo. Always creates four tyre stubs.

### Request

`multipart/form-data`

| Field | Required | Description |
|-------|----------|-------------|
| `file` | yes | Plate / vehicle JPEG or PNG |
| `plate` | no | e.g. `1234ABC`. If omitted, OCR reads the plate |

### Response `201`

```json
{
  "id": "7dd0f7b2-2b81-4865-a754-e7be8863e405",
  "vehicle": {
    "plate": "9463JNR",
    "country": "ES",
    "brand": "BMW",
    "model": "Z4",
    "modelEn": "Z4 Roadster",
    "version": "sDrive 28",
    "firstRegistrationDate": "2012-11-07",
    "fuelType": "Gasoline",
    "powerHP": "245",
    "powerKW": "180",
    "vin": "WBALL51090J241806",
    "tires": [
      {
        "tyreId": "a1111111-1111-4111-8111-111111111111",
        "position": "FRONT_LEFT",
        "name": null,
        "width": null,
        "height": null,
        "diameter": null,
        "loadIndex": null,
        "speedIndex": null
      },
      {
        "tyreId": "a2222222-2222-4222-8222-222222222222",
        "position": "FRONT_RIGHT",
        "name": null,
        "width": null,
        "height": null,
        "diameter": null,
        "loadIndex": null,
        "speedIndex": null
      },
      {
        "tyreId": "a3333333-3333-4333-8333-333333333333",
        "position": "REAR_LEFT",
        "name": null,
        "width": null,
        "height": null,
        "diameter": null,
        "loadIndex": null,
        "speedIndex": null
      },
      {
        "tyreId": "a4444444-4444-4444-8444-444444444444",
        "position": "REAR_RIGHT",
        "name": null,
        "width": null,
        "height": null,
        "diameter": null,
        "loadIndex": null,
        "speedIndex": null
      }
    ]
  }
}
```

`vehicle` is typed as OpenAPI schema **`VehicleDto`** (APIVehiculo-shaped fields + `tires[]`). Blank noise fields are omitted when stored. Homologated tire catalogs from the plate API are **not** exposed; `tires[]` are recognition stubs (`VehicleTireSlotDto`).

### Status codes

| Code | Meaning |
|------|---------|
| 201 | Registered |
| 400 | Bad/empty image or unreadable plate |
| 404 | Lookup miss (HTTP provider) |
| 503 | OCR / lookup unavailable |

### cURL

```bash
curl -i -X POST http://localhost:8000/api/vehicles \
  -F "file=@plate.jpg" \
  -F "plate=1234ABC"
```

Mock demo plates: `1234ABC` (SEAT Leon), `0000BBB` (VW Golf).

---

## `GET /api/vehicles/{id}`

Same fields as list rows: `hasReport`, `reportGenerated`, `reportCount`, `latestReport`.

```json
{
  "id": "7dd0f7b2-2b81-4865-a754-e7be8863e405",
  "vehicle": { "plate": "1234ABC", "brand": "SEAT", "tires": [/* … */] },
  "createdAt": "2026-11-28T16:22:45.541760+00:00"
}
```

After sidewall analyzes, size fields on the matching `tires[]` slot are filled from the tyre aggregate.



## `GET /api/vehicles/{id}/reports`

List all inspection reports for one vehicle (newest first). Same shape as `GET …/reports/{reportId}`.

```bash
curl http://localhost:8000/api/vehicles/<vehicleId>/reports
```

## `DELETE /api/vehicles/{id}`

Remove a registered vehicle from SQLite.

Also deletes:

- tyre stubs for that vehicle
- reports for that vehicle
- local plate image / report media folders when present

Cloud R2 video objects are **not** deleted.

### Status codes

| Code | Meaning |
|------|---------|
| 204 | Deleted |
| 404 | Unknown vehicle id |

### cURL

```bash
curl -i -X DELETE http://localhost:8000/api/vehicles/<vehicleId>
```

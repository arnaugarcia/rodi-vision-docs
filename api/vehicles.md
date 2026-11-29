# Vehicles API

Vehicles are registered from a plate photo (or known plate string), enriched via plate lookup (mock or APIVehiculo HTTP), and always get **four tyre stubs**. List/get rows also expose the **latest walk-around report** summary and filters.

## `GET /api/vehicles`

List every vehicle in SQLite, **newest first**.

### Query

| Param | Type | Meaning |
|-------|------|---------|
| `hasReport` | bool | Only vehicles with / without any report |
| `reportGenerated` | bool | Latest report is `ready` (PDF generated) or not |
| `reportStatus` | string | Latest status: `pending` | `processing` | `analyzed` | `ready` | `failed`, or `none` (no report) |

### Response `200`

Array of `VehicleRecordResponse`:

```json
[
  {
    "id": "eac5e362-a5dd-440b-931b-b58013de0508",
    "vehicle": {
      "plate": "9463JNR",
      "country": "ES",
      "brand": "BMW",
      "model": "Z4",
      "tires": [/* 4 VehicleTireSlotDto stubs */]
    },
    "createdAt": "2026-11-28T22:00:00+00:00",
    "hasReport": true,
    "reportGenerated": true,
    "reportCount": 1,
    "latestReport": {
      "reportId": "93fb7042-232a-42b9-a4d4-1e7c0495e214",
      "status": "ready",
      "reportGenerated": true,
      "pdfReady": true,
      "emailSent": true,
      "canGenerateReport": true,
      "videoUploaded": true,
      "videoUrl": "https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev/inspections/…/….mp4",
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

---

## `POST /api/vehicles`

Register a vehicle from a plate photo. Always creates four tyre stubs (`FRONT_LEFT`, `FRONT_RIGHT`, `REAR_LEFT`, `REAR_RIGHT`).

### Request

`multipart/form-data` — schema **`RegisterVehicleRequest`**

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
      }
    ]
  }
}
```

`vehicle` is OpenAPI **`VehicleDto`**. Homologated tire catalogs from the plate API are **not** exposed; `tires[]` are recognition stubs (`VehicleTireSlotDto`).

### `VehicleDto` fields

All optional except `plate`. Blank noise fields may be omitted when stored.

| Field | Notes |
|-------|--------|
| `plate` | Required |
| `country` | e.g. `ES` |
| `brand`, `model`, `modelEn`, `version` | |
| `modelStartDate`, `modelEndDate` | |
| `firstRegistrationDate`, `firstRegistrationDateEs` | |
| `co2`, `fuelCode`, `fuelType` | |
| `vehicleTypeCode`, `vehicleType` | |
| `fiscalPower`, `bodyTypeCode`, `bodyType` | |
| `transmissionTypeCode`, `transmissionType`, `gearboxType` | |
| `engineCapacityLiters`, `fuelSystemCode`, `fuelSystem` | |
| `valves`, `powerKW`, `powerHP`, `vin` | |
| `passengerCount`, `doorCount`, `weight`, `grossVehicleWeight` | |
| `displacementCcm`, `cylinders`, `engineCode`, `platformCodes` | |
| `environmentLabel`, `brandLogo` | |
| `tires` | `VehicleTireSlotDto[]` stubs |

### `VehicleTireSlotDto`

| Field | Notes |
|-------|--------|
| `tyreId` | Use this as `tyreId` on analyze |
| `position` | `FRONT_LEFT` | `FRONT_RIGHT` | `REAR_LEFT` | `REAR_RIGHT` | `SPARE` |
| `name` | Size string when known, e.g. `225/45R17` |
| `width`, `height`, `diameter` | Filled after sidewall analyze |
| `loadIndex`, `speedIndex` | |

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

Mock demo plates (`VEHICLE_LOOKUP_PROVIDER=mock`): `1234ABC` (SEAT Leon), `0000BBB` (VW Golf).

---

## `GET /api/vehicles/{id}`

Same shape as a list row: `VehicleRecordResponse` including `hasReport`, `reportGenerated`, `reportCount`, `latestReport`.

After sidewall analyzes, size fields on the matching `vehicle.tires[]` slot are filled from the tyre aggregate.

| Code | Meaning |
|------|---------|
| 200 | Found |
| 404 | Unknown id |

---

## `GET /api/vehicles/{id}/reports`

List all inspection reports for one vehicle (newest first). Each item is a full **`ReportStatusResponse`** (same as `GET …/reports/{reportId}`). See [reports.md](reports.md).

```bash
curl http://localhost:8000/api/vehicles/<vehicleId>/reports
```

---

## `DELETE /api/vehicles/{id}`

Remove a registered vehicle from SQLite.

Also deletes:

- tyre stubs for that vehicle
- reports for that vehicle
- local plate image / report media folders when present

Cloud R2 video objects are **not** deleted.

| Code | Meaning |
|------|---------|
| 204 | Deleted |
| 404 | Unknown vehicle id |

```bash
curl -i -X DELETE http://localhost:8000/api/vehicles/<vehicleId>
```

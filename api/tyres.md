# Tyres API

Tyre endpoints are **always scoped to a registered vehicle**.

## Positions

`FRONT_LEFT` | `FRONT_RIGHT` | `REAR_LEFT` | `REAR_RIGHT` | `SPARE`

Assigned when the vehicle is registered (stub creation).

## `GET /api/vehicles/{vehicleId}/tyres`

List all tyre stubs / analyses for the vehicle.

## `POST /api/vehicles/{vehicleId}/tyres/analyze`

### Request

`multipart/form-data`

| Field | Required | Description |
|-------|----------|-------------|
| `file` | yes | Sidewall JPEG/PNG |
| `tyreId` | yes | From `vehicle.tires[].tyreId` (must belong to this vehicle) |

Send the **same** `tyreId` again to merge another photo of that tyre.

### Response `200` (complete) / `202` (partial)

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

## `GET /api/vehicles/{vehicleId}/tyres/{tyreId}`

Fetch one tyre record for this vehicle.

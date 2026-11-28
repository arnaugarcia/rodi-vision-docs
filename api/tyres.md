# Tyres API

## Positions

`FRONT_LEFT` | `FRONT_RIGHT` | `REAR_LEFT` | `REAR_RIGHT` | `SPARE`

Positions are assigned when the vehicle is registered (stub creation). Analyze does not require a position field when `tyreId` is provided.

## `POST /api/tyres/analyze`

### Request

`multipart/form-data`

| Field | Required | Description |
|-------|----------|-------------|
| `file` | yes | Sidewall JPEG/PNG |
| `tyreId` | yes | From `vehicle.tires[].tyreId` |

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

`missing` lists incomplete size fields: `width` | `aspectRatio` | `construction` | `rimDiameter`.

### Status codes

| Code | Meaning |
|------|---------|
| 200 | Size complete |
| 202 | Partial — send another photo |
| 400 | Invalid image |
| 404 | Unknown `tyreId` |
| 503 | Vision backend unavailable |

### cURL

```bash
curl -i -X POST http://localhost:8000/api/tyres/analyze \
  -F "file=@sidewall.jpg" \
  -F "tyreId=a1111111-1111-4111-8111-111111111111"
```

---

## `GET /api/tyres/{tyreId}`

```json
{
  "tyreId": "a1111111-1111-4111-8111-111111111111",
  "position": "FRONT_LEFT",
  "vehicleId": "7dd0f7b2-2b81-4865-a754-e7be8863e405",
  "data": { },
  "missing": ["width", "aspectRatio", "construction", "rimDiameter"],
  "createdAt": "2026-11-28T16:22:45.541760+00:00",
  "updatedAt": "2026-11-28T16:25:10.000000+00:00"
}
```

# Inspection flow

```mermaid
flowchart LR
  A[Capture plate photo] --> B["POST /api/vehicles"]
  B --> C[Read vehicle.tires tyreIds]
  C --> D[Capture FRONT_LEFT sidewall]
  D --> E["POST /api/tyres/analyze tyreId"]
  E -->|missing not empty| D
  E -->|complete| F[Next position]
  F --> G[GET /api/vehicles/id]
```

1. Operator captures the plate (or types it).
2. `POST /api/vehicles` returns vehicle tech data + four `tyreId`s.
3. For each wheel, paste/select that position’s `tyreId` and capture sidewall photos until `missing` is `[]` (HTTP 200).
4. Refresh `GET /api/vehicles/{id}` to see size fields populated on `tires[]`.

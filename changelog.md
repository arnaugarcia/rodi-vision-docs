# Changelog

## 0.3.0

- Hexagonal + DDD modules for vehicles and tyres.
- Full APIVehiculo-shaped vehicle payload (cached HTTP or mock).
- Vehicle register always creates four tyre stubs with `tyreId`s.
- Tyre analyze uses form `tyreId` (no `X-Tyre-Scan-Id` / `X-Tyre-Id` headers).
- `GET /api/tyres/{tyreId}`.
- Docs moved to this repository.

## 0.2.0

- Initial Gemini tyre analyze + vehicle register stub/mock.

# Rodi Vision — Documentation

HackEPS 2026 project docs for **Rodi Motor Services** vehicle inspection.

**API code:** [arnaugarcia/rodi-vision-api](https://github.com/arnaugarcia/rodi-vision-api)

## Contents

| Doc | Description |
|-----|-------------|
| [setup.md](setup.md) | Local / Docker / VPS setup & env vars |
| [architecture.md](architecture.md) | Hexagonal + DDD layout |
| [api/overview.md](api/overview.md) | HTTP surface & conventions |
| [api/vehicles.md](api/vehicles.md) | Vehicle registration |
| [api/tyres.md](api/tyres.md) | Tyre sidewall recognition |
| [api/reports.md](api/reports.md) | Video upload / analyze / deferred PDF + email |
| [flows/inspection.md](flows/inspection.md) | End-to-end operator flow |
| [ui/README.md](ui/README.md) | **Operator UI** (placeholder — not shipped yet) |
| [changelog.md](changelog.md) | Notable API changes |

## Quick links (API)

| Surface | URL |
|---------|-----|
| OpenAPI / Swagger | `http://localhost:8000/docs` |
| Health | `GET /api/health` |
| Production (VPS) | `http://93.189.91.223/docs` |

Temporary HTML harnesses in the API repo (`/` tyres, `/vehicles`) are **dev-only** and not the product UI. See [ui/README.md](ui/README.md) for the planned operator experience.

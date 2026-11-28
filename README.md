# Rodi Vision — Documentation

HackEPS 2026 project docs for **Rodi Motor Services** vehicle inspection.

**API code:** [arnaugarcia/rodi-vision-api](https://github.com/arnaugarcia/rodi-vision-api)

## Contents

| Doc | Description |
|-----|-------------|
| [setup.md](setup.md) | Local / Docker setup & env vars |
| [architecture.md](architecture.md) | Hexagonal + DDD layout |
| [api/overview.md](api/overview.md) | HTTP surface & conventions |
| [api/vehicles.md](api/vehicles.md) | `POST/GET /api/vehicles` |
| [api/tyres.md](api/tyres.md) | `POST /api/tyres/analyze`, `GET /api/tyres/{tyreId}` |
| [api/reports.md](api/reports.md) | Video → Whisper → PDF email |
| [flows/inspection.md](flows/inspection.md) | Register vehicle → scan tyres |
| [changelog.md](changelog.md) | Notable API changes |

## Quick links

- Swagger: `http://localhost:8000/docs`
- Vehicle UI: `http://localhost:8000/vehicles`
- Tyre UI: `http://localhost:8000/`

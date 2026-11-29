# Rodi Vision — Documentation

HackEPS 2026 project docs for **Rodi Motor Services** vehicle inspection.

| Repo | Role |
|------|------|
| [arnaugarcia/rodi-vision-api](https://github.com/arnaugarcia/rodi-vision-api) | FastAPI backend |
| [arnaugarcia/rodi-vision-ui](https://github.com/arnaugarcia/rodi-vision-ui) | Expo operator app (phone + optional Ray-Ban Meta) |
| [arnaugarcia/rodi-vision-docs](https://github.com/arnaugarcia/rodi-vision-docs) | This documentation |

## Live in the cloud

The stack is **deployed and reachable** for demos (API **0.7.6**):

| | |
|--|--|
| API (HTTPS) | https://web-seminar-controller-polyester.trycloudflare.com |
| API (VPS) | http://93.189.91.223 |
| Swagger | https://web-seminar-controller-polyester.trycloudflare.com/docs |
| R2 videos | https://pub-9344d4e5bf6f4a17afb260fb09e1ffb5.r2.dev |
| UI | Expo app → cloud API by default |

Full topology, env, and smoke checks: **[deploy.md](deploy.md)**.

## Contents

| Doc | Description |
|-----|-------------|
| [deploy.md](deploy.md) | **Cloud deployment** (VPS, Tunnel, R2, live URLs) |
| [setup.md](setup.md) | Local / Docker / VPS setup & env vars |
| [architecture.md](architecture.md) | Hexagonal + DDD layout (API + UI) |
| [api/overview.md](api/overview.md) | HTTP surface & conventions |
| [api/vehicles.md](api/vehicles.md) | Vehicle registration |
| [api/tyres.md](api/tyres.md) | Tyre sidewall recognition |
| [api/reports.md](api/reports.md) | Video upload (analyze only) → PDF + email |
| [flows/inspection.md](flows/inspection.md) | **Operator flow as the Expo app runs it** (order + APIs) |
| [ui/README.md](ui/README.md) | Operator UI screens, capture, env, OpenAPI sync |
| [changelog.md](changelog.md) | Notable changes |

## Quick links

| Surface | URL |
|---------|-----|
| Cloud API health | https://web-seminar-controller-polyester.trycloudflare.com/api/health |
| Cloud Swagger | https://web-seminar-controller-polyester.trycloudflare.com/docs |
| Local Swagger | `http://localhost:8000/docs` |
| UI repo | https://github.com/arnaugarcia/rodi-vision-ui |

Temporary HTML harnesses in the API repo (`/` tyres, `/vehicles`) are **dev-only**. The product UX is the Expo app documented in [ui/README.md](ui/README.md).

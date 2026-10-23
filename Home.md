# AstroLumina Frontend Wiki

Professional astrology services — natal charts, karmic charts, consultations and personalized forecasts. The React 18 + TypeScript + Vite SPA behind `astrolumina.pages.dev` and the Docker-served site, calling the three AstroLumina backends: the [Astrology API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AstrologyAPI/wiki), the [Payment API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki) and the [Booking API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-BookingAPI/wiki).

## Pages

| Page | Purpose |
|---|---|
| [Architecture](Architecture) | Tech stack, routes, configuration rendering, API structure |
| [Development](Development) | Local setup, scripts, environment variables |
| [Security](Security) | Nginx hardening, security headers, CSP, secret placement |
| [Deployment](Deployment) | Nginx container, runtime config substitution, Cloudflare Pages, CI/CD |

## Related repositories

- Backend wikis: [AstrologyAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AstrologyAPI/wiki) · [PaymentAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki) · [BookingAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-BookingAPI/wiki)
- [AstroLumina-DockerCompose wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki) — Compose orchestration (Traefik, blue-green)
- [AstroLumina-Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) / [AstroLumina-Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm) — cluster manifests consumed by the staging promotion flow
- [AstroLumina-Monitoring wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki) — nginx-prometheus-exporter metrics for the frontend

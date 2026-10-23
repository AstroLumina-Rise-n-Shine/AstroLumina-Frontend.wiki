# Deployment

## Docker (Nginx image)

The Dockerfile builds the SPA with `node:24-alpine` and serves it from `nginx:alpine`:

- The base-image hardening steps and the unprivileged runtime are described in [Security](Security).
- `EXPOSE 8080`; `CMD` runs `/docker-entrypoint-astrolumina.sh`, which substitutes every `__PLACEHOLDER__` token in `env.js`, `index.html` and the CSP include before `exec nginx -g "daemon off;"`.
- In the DockerCompose repo the frontend image is `ghcr.io/astrolumina-rise-n-shine/astrolumina-frontend:<tag>` with `expose: 80` behind Traefik in staging/production (see the [DockerCompose Blue-Green](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki/Blue-Green) page).

## Cloudflare Pages

`wrangler.toml` drives the Pages deployment:

- Project `astrolumina`; production environment name `Astrolumina`.
- Build command `npm run build:cloudflare`; output directory `dist`; compatibility flag `nodejs_compat`; `NODE_VERSION = "24"`.

## Images

Automatically built and pushed to GitHub Container Registry with the semver pattern (`{{version}}`, `{{major}}.{{minor}}`, `{{major}}`):

```
ghcr.io/astrolumina-rise-n-shine/astrolumina-frontend:latest
```

The pipeline derives the next tag from `VERSION.json` — currently `major: 2`, `minor: 0`.

## CI/CD pipeline

Same four workflows as the API repos: `build-deploy.yml`, `promote-staging.yml`, `security-scan.yml` ([Security](Security)) and `unit-tests.yml`.

1. **Auto-version** on a PR merged to `main` (or a manual dispatch, which always forces a new version): reads `VERSION.json`, increments the patch, creates and pushes a git tag. Docs/infra-only merges reuse the latest tag and cut no new image.
2. **Docker build** from the new tag to GHCR.

```mermaid
flowchart LR
    PR["PR merged to main"] --> CD["change detection<br/>(app code only)"]
    CD -->|"code changed"| TAG["git tag"]
    CD -->|"docs/infra only"| SKIP["reuse latest tag, no image"]
    TAG --> IMG["Build & push image<br/>ghcr.io/...astrolumina-frontend"]
    IMG --> PROMO["Promote Staging workflow<br/>(after build succeeds)"]
    PROMO -->|"staging idle-color bump + live flip"| PRS["PRs to Kubernetes / Helm / DockerCompose repos"]
    PRS -->|"human merges"| APPLY["Apply on the staging host"]
```

The `Promote Staging` workflow opens one PR per orchestration repo (`AstroLumina-Kubernetes`, `AstroLumina-Helm`, `AstroLumina-DockerCompose`) bumping the idle-color image (`10-frontend-deployment.yaml`) and flipping the live routing selector for staging; merge stays manual (a human merges each promotion PR). Cluster-side deployment of these manifests is owned by the [Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) and [Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm) repos.

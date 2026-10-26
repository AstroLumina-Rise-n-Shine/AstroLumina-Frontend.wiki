# Development

## Prerequisites

- Node.js 24 (pinned in `.nvmrc`, `wrangler.toml` build environment, and CI).
- npm install (`npm ci`).

## Commands

```bash
# Install
npm install

# Development server (Vite)
npm run dev

# Lint / type-check / tests
npm run lint
npm run typecheck
npm test

# Production build and preview
npm run build      # tsc --noEmit && vite build
npm run preview
```

`npm run build:cloudflare` installs dev dependencies and builds — the command used by Cloudflare Pages (see [Deployment](Deployment)).

## Environment variables

Create an `.env` file in the project root (values below are the local-development example from the README):

```env
NODE_ENV=development|staging|production

FRONTEND_SERVER_PORT=5173

FRONTEND_SENTRY_DSN=<sentry-dsn>

REVOLUT_PAY_PUBLIC_KEY=<revolut-pay-public-key>
REVOLUT_PAY_API_VERSION=2026-08-17

R2_BASE_URL=https://pub-xxx.r2.dev

ASTROLOGY_API_SERVER_DC_PORT=3031
ASTROLOGY_API_SERVER_DC_DNS=localhost
ASTROLOGY_API_SERVER_K8S_PORT=3031
ASTROLOGY_API_SERVER_K8S_DNS=localhost
BOOKING_API_SERVER_DC_PORT=3033
BOOKING_API_SERVER_DC_DNS=localhost
BOOKING_API_SERVER_K8S_PORT=3033
BOOKING_API_SERVER_K8S_DNS=localhost
PAYMENT_API_SERVER_DC_PORT=3032
PAYMENT_API_SERVER_DC_DNS=localhost
PAYMENT_API_SERVER_K8S_PORT=3032
PAYMENT_API_SERVER_K8S_DNS=localhost
FRONTEND_SERVER_DC_PORT=5173
FRONTEND_SERVER_DC_DNS=localhost
FRONTEND_SERVER_K8S_PORT=5173
FRONTEND_SERVER_K8S_DNS=localhost

ASTROLOGY_API_URL=http://localhost:3031
PAYMENT_API_URL=http://localhost:3032
BOOKING_API_URL=http://localhost:3033
```

The app fails at startup if the required variables are missing (no default values).

### API base URLs

The frontend calls the backends through `ASTROLOGY_API_URL`, `PAYMENT_API_URL` and `BOOKING_API_URL`:

- In the Docker Compose context, `docker-compose.yml` maps each of them to its `*_API_DC_URL` counterpart, so the three values always follow the Compose endpoints.
- For external hosting — e.g. frontend on Cloudflare with APIs elsewhere — set the three `*_API_URL` variables directly to the public API addresses.

`REVOLUT_PAY_PUBLIC_KEY` and `REVOLUT_PAY_API_VERSION` are the only Revolut Pay keys that belong to the frontend; the secret key (`REVOLUT_PAY_SECRET_KEY`) stays on the PaymentAPI backend (see [Security](Security)).

## Tests

Suites live in `test/` (config validation, config rendering, location data, shared setup in `test/setup-env.ts`), run with `npm test` (`node:test` via tsx).

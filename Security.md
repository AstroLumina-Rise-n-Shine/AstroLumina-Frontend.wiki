# Security

## What lives where

- Never expose the secret key (`REVOLUT_PAY_SECRET_KEY`) in frontend code — only the public key (`REVOLUT_PAY_PUBLIC_KEY`) and API version (`REVOLUT_PAY_API_VERSION`) ship to the browser.
- All secret keys belong to the backends; CORS is configured on each API and rate limiting is enabled there (see each backend's wiki).

## Nginx hardening (Docker image)

The container runs nginx as the **unprivileged `nginx` user** (listener moved to `8080`, non-root cannot bind 80; PID file under `/tmp`; writable cache dirs via chown) with:

- `server_tokens off` — never advertise the nginx version.
- `client_max_body_size 1m` — the site is a static SPA; oversized POSTs are never buffered.
- Gzip (`level 6`, `gzip_vary`, `gzip_proxied any`) for text/JSON/SVG/etc.
- Static assets cached for 1 year with `Cache-Control: public, immutable` — with a negative lookahead so `env.js` (runtime config) is **excluded** from the immutable cache.
- Base-image CVE fixes: selective `apk add --upgrade tiff expat pcre2 libx11` (e.g. libx11 fixed by CVE-2026-88806 in 1.8.14-r0) instead of a non-deterministic full `apk upgrade`.

## Security headers

`nginx-security-headers.conf` — a single include used at server level **and** in every location that sets its own `add_header` (location-level headers would otherwise replace inherited ones):

| Header | Value / note |
|---|---|
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `X-XSS-Protection` | `0` — the legacy auditor is explicitly disabled; the CSP is the XSS control |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), interest-cohort=()` |
| `Cross-Origin-Opener-Policy` | `same-origin-allow-popups` — needed so Revolut Pay widget 3-D Secure popups keep `window.opener`, while isolating from cross-origin openers |
| `Cross-Origin-Resource-Policy` | `same-origin` |
| `X-Permitted-Cross-Domain-Policies` | `none` |
| `Content-Security-Policy` | Mirrors the `index.html` meta CSP directive-for-directive via `__PLACEHOLDER__` tokens substituted at container start — keeps header and meta tag describing the same origins |

The CSP allows Revolut Pay origins (`*.revolut.com` scripts/frames/connect), Google Fonts, `*.r2.dev` fonts/connections, Cloudflare insights, Sentry (`*.sentry.io` connect) and the API origins rendered from the `*_SERVER_DC_*` / `*_SERVER_K8S_*` endpoint pairs, plus the `*.onrender.com` fallback endpoints; `object-src 'none'; base-uri 'self'`.

Keep `nginx-security-headers.conf` and the `index.html` meta CSP in sync — same placeholders, same origins.

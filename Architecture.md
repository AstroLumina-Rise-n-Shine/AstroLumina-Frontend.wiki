# Architecture

## Platform

| Component | Repository |
|---|---|
| React SPA (dev port 5173, container port 8080) | `AstroLumina-Frontend` |
| Astrology API (Express, container port 3031) | `AstroLumina-AstrologyAPI` |
| Payment API — Stripe (container port 3032) | `AstroLumina-PaymentAPI` |
| Booking API — Cal.com (container port 3033) | `AstroLumina-BookingAPI` |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS + Custom CSS (cosmic/glassmorphism) |
| Routing | React Router |
| HTTP | Axios |
| Payments | Stripe (Embedded Checkout) |
| Booking | Cal.com (`@calcom/embed-react`) |
| PDF | jsPDF + jspdf-autotable |
| Date | flatpickr |
| Location | country-state-city |
| Icons | Lucide React |
| Fonts | Playfair Display + Inter |
| Deployment | Cloudflare Pages, Docker/Nginx |

## Request flow

```mermaid
flowchart TD
    U["Browser"] -->|"SPA served by Nginx (container :8080) / Cloudflare Pages"| SPA["React SPA"]
    SPA -->|"ASTROLOGY_API_URL"| AA["AstrologyAPI :3031"]
    SPA -->|"PAYMENT_API_URL"| PA["PaymentAPI :3032<br/>(Stripe Embedded Checkout)"]
    SPA -->|"BOOKING_API_URL"| BA["BookingAPI :3033<br/>(Cal.com, availability)"]
    SPA -->|"R2_BASE_URL"| R2["Cloudflare R2 (PDFs)"]
```

The SPA is a static bundle; all API calls flow through the three backend base URLs (`ASTROLOGY_API_URL`, `PAYMENT_API_URL`, `BOOKING_API_URL`) configured at deploy time.

## Routes (src/main.tsx)

| Path | Page |
|---|---|
| `/` | `App` (home) |
| `/despre-mine` · `/contact` · `/servicii` | About, Contact, Services |
| `/servicii/calculatorul-astral` · `/servicii/calculatorul-fazei-lunare` | Astral / Moon-phase calculators |
| `/astrograma/lumina-natala-si-karmica` · `/astrograma/lumina-relationala` · `/astrograma/lumina-previzionala` | Three booking flows (form → availability → payment → confirmation) |
| `/produse` · `/produse/ghidul-lui-saturn-in-berbec` · `/produse/soarele-stralucirea-ta` | Products (email + payment steps) |
| `/evenimente` · `/evenimente/rezervare/:id` | Events and constellation-event booking |
| `*` | `NotFound` |

All non-root routes are lazy-loaded inside a Suspense fallback (`RouteFallback`), wrapped in a global `LoadingProvider`.

## Configuration rendering

Runtime configuration is baked at container start: `docker-entrypoint.sh` substitutes `__PLACEHOLDER__` tokens in three files — `env.js` (exposes `window.ENV`), `index.html`, and the CSP include (`nginx-security-headers.conf`, served from writable `/var/cache/nginx`). Tokens include `__NODE_ENV__`, `__FRONTEND_SERVER_PORT__`, `__FRONTEND_SENTRY_DSN__`, `__STRIPE_PK__`, `__R2_BASE_URL__`, the `*_API_URL` values, and the `*_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` pairs. `src/config/index.ts` validates the resulting environment with Zod and the app fails at startup if a required variable is missing. In the Compose context, `docker-compose.yml` maps the `*_API_URL` values to their `*_API_DC_URL` counterparts (see [Development](Development)).

## API structure (consumed)

- **AstrologyAPI** — `POST /api/v2/:lang/birth-data`, `POST /api/v2/:lang/astral-data(/:type)`, `POST /api/v2/:lang/astral-chart`, `GET /health`
- **PaymentAPI** — `POST /create-checkout-session/:product`, `GET /session-status?session_id=`, `GET /products`, `GET /health`
- **BookingAPI** — `GET /api/event-types`, `GET /api/bookings`, `POST /api/bookings`, `GET /api/availability/slots`, `GET /health`

## Design system

- Primary colors: Cosmic Purple (`#7C3AED`) + Gold (`#CA8A04`); background Midnight Dark (`#0a0a1a`)
- Fonts: Playfair Display (headings) + Inter (body)
- Style: glassmorphism with cosmic effects; animations (shooting stars, floating particles, shimmer)

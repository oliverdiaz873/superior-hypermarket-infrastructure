# Security and Networking — Production

Verified architecture-level security controls for the Hipermercado Superior production deployment. "Verified" means confirmed in source code and/or live production responses during the December 2026 audit. Settings that could not be inspected are listed under [Unverified](#unverified-settings) and must not be assumed.

## Transport and edge

| Control | Status | Evidence |
|---|---|---|
| HTTPS everywhere | VERIFIED | Vercel edge TLS; Render served behind Cloudflare (`server: cloudflare`, `x-render-origin-server: Render`); `Strict-Transport-Security: max-age=31536000; includeSubDomains` on the API |
| Vercel Preview Protection | VERIFIED | Preview deployments require authentication; access validated via `vercel curl` |
| Angular host validation | VERIFIED | `NG_ALLOWED_HOSTS` allowlist enforced by `@angular/ssr`; disallowed hosts receive HTTP 400 (verified in production logs) |
| Trusted proxy headers (Angular SSR) | VERIFIED | `trustProxyHeaders: true` is scoped by Angular to five fixed `x-forwarded-*` headers (`for`, `host`, `port`, `proto`, `prefix`), each format-validated; Vercel overwrites `x-forwarded-for` at the edge. Any other `x-forwarded-*` still disables SSR |

## API (`superior-hypermarket-api`)

| Control | Status | Evidence |
|---|---|---|
| Helmet security headers | VERIFIED | `app.use(helmet())` (`src/app.ts`); live CSP: `default-src 'self'`, `object-src 'none'`, `frame-ancestors 'self'`, `upgrade-insecure-requests` |
| CORS whitelist | VERIFIED | `cors({ origin: config.corsOrigin, credentials: true })` — explicit origin list, not `*` (`src/app.ts`) |
| JWT in httpOnly cookies | VERIFIED | `AUTH_COOKIE_HTTPONLY/SECURE/SAMESITE` config; token never exposed to JavaScript |
| Rate limiting | VERIFIED | General limiter plus dedicated limiters for auth and uploads (`getUserAndIpKeys`, uploads: 60 req/window, admin-only) |
| Input validation | VERIFIED | `validateRequiredFields` middleware on upload routes; `isSafeStorageKey` guards object keys against path traversal |
| Trust proxy | VERIFIED | `app.set("trust proxy", 1)` — correct for a single reverse proxy (Render/Cloudflare) |

## Database and storage

| Control | Status | Evidence |
|---|---|---|
| MongoDB credentials | VERIFIED (mechanism) | Atlas `mongodb+srv` URI only in Render env vars; never in repositories |
| Private object bucket | VERIFIED | Tigris bucket serves no public objects; all reads via SigV4 presigned GET URLs generated per-request by the API |
| Upload authorization | VERIFIED | `POST /api/admin/uploads/presigned` requires `authMiddleware` + `authorizeRole("admin")` + rate limit |
| Presigned URL hygiene | VERIFIED | Upload URLs are PUT-only with `CacheControl: immutable`; GET URLs are SigV4-signed, deterministic per 6 h window, max 7-day validity; no file bytes transit the API |

## CI/CD and repositories

| Control | Status | Evidence |
|---|---|---|
| GitHub Actions permissions | VERIFIED | `permissions: contents: read` on E2E workflow; per-repo workflows use default read scopes; GitHub App token scoped to two repositories |
| Secret handling | VERIFIED | All credentials live in platform env vars / GitHub secrets; `.env*` files gitignored; `.env.example` files contain names/placeholders only |
| E2E isolation | VERIFIED | E2E runs against ephemeral `mongo:7` service + DB `hypermarket_e2e` with guard rails rejecting non-local URIs; never touches production |

## Local development networking

VERIFIED in `compose.yaml`: two bridge networks (`frontend`, `backend`); only the API joins both, so frontends cannot resolve `mongo:27017`; all published ports bound to `127.0.0.1`; named volumes `mongo-data` / `api-storage`. This isolation is a development control and does not apply to production, where network boundaries are the platforms' responsibility.

## Unverified settings

The following could **not** be inspected during the audit and must not be presented as configured:

- MongoDB Atlas IP allowlist / network access rules.
- Atlas backup, snapshot, or PITR configuration.
- Tigris bucket CORS policy.
- Render environment variable values and service settings (dashboard access required).
- GitHub branch protection / required-status-check rules.
- Vercel environment variable values (names only were audited).

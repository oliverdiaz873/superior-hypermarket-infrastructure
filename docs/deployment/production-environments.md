# Production Environments

Inventory of the verified production deployment. Values of environment variables are intentionally omitted; only names and purposes are documented.

## Deployment inventory

| Component | Platform | URL | Runtime | Rendering |
|---|---|---|---|---|
| Angular storefront | Vercel | <https://superior-hypermarket-storefront-ang.vercel.app> | Node.js (project setting 26.x) | SSR via `@angular/ssr` serverless function |
| Next.js storefront | Vercel | <https://superior-hypermarket-storefront-nex.vercel.app/es> | Node.js (project setting 26.x) | Next.js 16 SSR/SSG per route |
| Admin dashboard | Vercel | <https://superior-hypermarket-dashboard.vercel.app> | Static | CSR (Angular build served as static files) |
| API | Render | <https://superior-hypermarket-api.onrender.com> | Node.js | Express HTTP service |
| Database | MongoDB Atlas | Atlas cluster URI (env `MONGODB_URI`) | Managed | — |
| Object storage | Tigris | `t3.storage.dev` bucket `superior-hypermarket-storage` | S3-compatible | Private; SigV4 presigned access |

## Build and deployment overview

- **Vercel projects** (team `oliver-antonio-diazs-projects`): auto-deploy on push to `main` via the GitHub integration. Build command `npm run build`; framework detection per project.
  - Angular: `vercel.json` uses legacy `routes` — `^/$ → /api` **before** `handle: filesystem` (required so `/` reaches the SSR function instead of the static `index.csr.html`), then catch-all `/(.*) → /api`. `functions.api/index.mjs` re-exports the SSR server bundle.
  - Next.js: `next.config.ts` rewrites `/api/*` and `/uploads/*` to the API origin defined by the build-time `API_URL` environment variable (Render origin in production). There is no `vercel.json` in this repository.
  - Dashboard: `vercel.json` rewrites `/api/*` to the Render origin; catch-all to `index.html`.
- **Render**: serves the API. The exact deploy mechanism (Git auto-deploy vs. container registry) is **unverified** — the repo contains no `render.yaml`; see [Known limitations](#known-limitations-and-unverified-items).

## Environment variables (names only)

### API (Render)

| Variable | Purpose |
|---|---|
| `PORT`, `NODE_ENV` | Listen port, environment mode |
| `MONGODB_URI` | Atlas connection string (secret) |
| `MONGODB_BACKUP_URI` | Optional backup connection |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | JWT signing (secret) |
| `AUTH_COOKIE_*` (5 vars) | httpOnly cookie name/flags |
| `CORS_ORIGIN` | Allowed browser origins (comma-separated) |
| `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX_REQUESTS` | General rate limit |
| `STORAGE_PROVIDER` | `local` or `s3` |
| `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET`, `S3_PUBLIC_URL` | Tigris/S3 configuration (secrets) |
| `R2_*` equivalents | Cloudflare R2 aliases accepted by config |
| `UPLOAD_MAX_SIZE_BYTES`, `UPLOAD_PRESIGN_EXPIRES_SECONDS` | Upload constraints |
| `STORAGE_LOCAL_DIR`, `STORAGE_PUBLIC_BASE_URL`, `STORAGE_PUBLIC_RELATIVE`, `BACKUP_DIR` | Local-storage mode / ops |

### Angular storefront (Vercel)

| Variable | Purpose |
|---|---|
| `API_TARGET` | Backend origin used by the `/api`+`/uploads` proxy (Render URL in production) |
| `NG_ALLOWED_HOSTS` | SSR host allowlist — **Production scope only** |

### Next.js storefront (Vercel)

| Variable | Purpose |
|---|---|
| `API_URL` | API origin for `next.config.ts` rewrites. Must exist at build time; whether it is set in the Vercel project is **PARTIALLY VERIFIED** |

### Dashboard (Vercel)

None required at runtime — `apiBaseUrl` is the build-time constant `'/api'` (`environment.production.ts`).

## Production vs. Preview behavior

- **Production**: Angular SSR is active and verified (server-rendered HTML with `ng-state` on all routes). Host allowlist enforced.
- **Preview**: Vercel Preview Protection is on. Angular previews currently fall back to **CSR** because `NG_ALLOWED_HOSTS` does not include preview hostnames — a pre-existing scope limitation, not a defect. Adding a stable preview alias to the variable would enable SSR previews.

## Known limitations and unverified items

- **Node.js 26.x**: reported as discontinued by the current Vercel CLI for new builds. Migration to Node 24 LTS is recommended but requires dependency compatibility verification; it is a separate operational task.
- **Render free tier**: cold starts observed (~27 s). Consider a paid instance or documented warm-up if latency matters.
- **No staging environment** was verified anywhere in the ecosystem.
- **Render deploy mechanism**: unverified (see above).
- **Atlas backups / IP allowlist, Tigris bucket CORS, branch protection rules**: unverified — see [../architecture/security-and-networking.md](../architecture/security-and-networking.md#unverified-settings).
- **Production backups**: no backup or retention procedure for Atlas or Tigris is documented or verified in this repository. Verify Atlas backup/PITR and define an object-storage backup/retention policy separately.

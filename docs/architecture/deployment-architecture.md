# Deployment Architecture — Production

Central documentation for the production deployment of the **Hipermercado Superior** ecosystem. This document is the single source of truth for where each component runs, which platform hosts it, and how the components communicate. Local development infrastructure is documented separately in [../ARCHITECTURE.md](../ARCHITECTURE.md) and must not be confused with production.

![Deployment architecture diagram](deployment-architecture.svg)

## 1. Ecosystem overview

The ecosystem is composed of **seven independent GitHub repositories** under `oliverdiaz873`. There is no monorepo and no shared runtime: each repository builds and deploys independently.

| Repository | Role | Production runtime |
|---|---|---|
| `superior-hypermarket-api` | Express REST API, business logic, MongoDB access, object-storage integration | Render |
| `superior-hypermarket-storefront-angular` | Public customer storefront, Angular 21 with SSR | Vercel (serverless function) |
| `superior-hypermarket-storefront-next` | Public customer storefront, Next.js 16 App Router | Vercel |
| `superior-hypermarket-dashboard` | Administrative panel, Angular CSR | Vercel (static) |
| `superior-hypermarket-e2e` | Cross-repository Playwright test harness | GitHub Actions only (not deployed) |
| `superior-hypermarket-dev-tools` | Local developer orchestration CLI | Local only (not deployed) |
| `superior-hypermarket-infrastructure` | Architecture docs, Dockerfiles, Compose | Local only (not deployed) |

## 2. Platform responsibilities

| Platform | Responsibility |
|---|---|
| **Vercel** (`oliver-antonio-diazs-projects` team) | Edge hosting for the three frontends; SSR function for Angular; `/api` rewrites/proxy to Render; Preview Deployments with protection |
| **Render** | Hosts the single backend API service (Express + Mongoose). Free-tier instance; cold starts are possible after idle periods |
| **MongoDB Atlas** | Managed document database. Production database name: `hypermarket` |
| **Tigris** | S3-compatible private object storage for product images (`t3.storage.dev`) |
| **GitHub + Actions** | Source of truth, per-repo CI (lint/format/test/build), cross-repo E2E orchestration, deployment triggers |
| **Docker (local)** | Full local stack for development. **Not** used in production |

## 3. Production deployments

### 3.1 Frontends — Vercel

| App | Production URL | Framework / rendering | API access |
|---|---|---|---|
| Angular storefront | <https://superior-hypermarket-storefront-ang.vercel.app> | Angular 21, **SSR verified in production** | Same-origin `/api/*` proxied by the `api/index.mjs` serverless function to `API_TARGET` (Render) |
| Next.js storefront | <https://superior-hypermarket-storefront-nex.vercel.app/es> | Next.js 16 App Router, `next-intl` locales `/es` and `/en` | Same-origin `/api/*` rewritten to the Render API |
| Admin dashboard | <https://superior-hypermarket-dashboard.vercel.app> | Angular CSR static build | Same-origin `/api/*` rewritten to the Render API |

All three Vercel projects currently run on the **Node.js 26.x** project setting. The current Vercel CLI reports 26.x as discontinued for new builds; migrating to Node 24 LTS is a pending operational task that requires compatibility verification and is tracked separately — it is not part of this documentation change.

**Preview deployments**: Vercel Preview Protection is enabled. Angular previews may render the CSR fallback because `NG_ALLOWED_HOSTS` currently covers the production hostname only; SSR in previews requires adding the preview hostname to that variable.

### 3.2 Backend API — Render

- **URL**: <https://superior-hypermarket-api.onrender.com>
- **Runtime**: Node.js, Express + TypeScript (`src/app.ts`, `src/server.ts`).
- **Health endpoints**: `GET /api/health` (liveness + Mongo status), `GET /health`, `GET /ready` (readiness; HTTP 503 when MongoDB is not ready).
- **Observability note**: the service runs on Render's free tier and exhibits cold starts (a ~27 s first response was observed after an idle period). This is an operational limitation, not a defect.
- **Deployment mechanism**: PARTIALLY VERIFIED — the repository contains no `render.yaml` and no Dockerfile; the production image is likely built from `docker/api/Dockerfile` in this repository, but the exact Render deploy trigger (Git auto-deploy vs. registry) was not confirmed.

### 3.3 Database — MongoDB Atlas

- Managed MongoDB Atlas cluster; database `hypermarket`; collections verified via `listIndexes`: `products`, `users`, `orders`, `brands`, `categories`, `offers`, `inventory`, `carts`, `addresses`, `auditlogs`, `contactmessages`, `inventory_movements`.
- The API connects through `MONGODB_URI` (Atlas `mongodb+srv` URI held as a Render environment variable; never committed).
- Atlas network access controls (IP allowlist) and managed backup/PITR configuration were **not verified** during the audit and should be confirmed in the Atlas console.

### 3.4 Object storage — Tigris

- S3-compatible private bucket `superior-hypermarket-storage` on `t3.storage.dev`.
- The bucket is **private**: objects are never served by public URL. The API issues SigV4 presigned URLs for both uploads (PUT) and reads (GET). See [data-flow.md](data-flow.md#3-image-upload-and-retrieval-flow).
- Bucket CORS configuration was **not verified** during the audit.

## 4. Request flow summary

```
Browser ──HTTPS──► Vercel frontend ──same-origin /api/*──► Render API ──► MongoDB Atlas
     │                                          │
     └── presigned PUT/GET ────────────────────► Tigris (direct, no API transit)
```

Details, including the per-frontend proxy implementations and the image flows, are in [data-flow.md](data-flow.md). Security controls are in [security-and-networking.md](security-and-networking.md). Environment inventory and CI/CD are in [../deployment/production-environments.md](../deployment/production-environments.md) and [../deployment/ci-cd.md](../deployment/ci-cd.md).

## 5. What is NOT production

- **Docker Compose** (`compose.yaml`, `docker/`) runs the entire stack locally for development. It is not a staging or production environment.
- **`superior-hypermarket-e2e`** executes inside GitHub Actions against an ephemeral MongoDB service and locally spawned applications. It never targets production.
- **`superior-hypermarket-dev-tools`** is a developer convenience CLI for local orchestration only.
- **Staging**: no staging environment was verified. `docs/ARCHITECTURE.md` documents staging resource separation as an open infrastructure decision for the containerized stack.

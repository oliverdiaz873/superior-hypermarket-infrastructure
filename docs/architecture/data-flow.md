# Data Flow — Production

Verified communication paths between browsers, the three Vercel frontends, the Render API, MongoDB Atlas, and Tigris. Everything in this document was confirmed against source code and live production responses; unverified items are marked explicitly.

## 1. User request flow

```
Browser ──HTTPS──► Vercel frontend ──same-origin /api/*──► Render API ──► MongoDB Atlas
```

All three frontends consume the **same REST API** (`/api/products`, `/api/offers`, `/api/auth`, `/api/cart`, `/api/orders`, `/api/admin/*`, … — route table in `superior-hypermarket-api/src/app.ts`). No frontend talks to MongoDB or Tigris control-plane directly; the API is the only component with database credentials.

The same-origin `/api/*` hop is implemented differently per frontend:

| Frontend | Mechanism | Detail |
|---|---|---|
| **Angular storefront** | Vercel serverless function `api/index.mjs` → Node handler (`server.mjs`) | The function re-exports the Angular SSR server, which proxies `/api` and `/uploads` to `API_TARGET` (the Render URL) over HTTPS. During SSR, API data is fetched server-side through the same proxy. `trustProxyHeaders` is enabled so Vercel's `x-forwarded-*` headers do not disable SSR; `NG_ALLOWED_HOSTS` still validates the Host. |
| **Next.js storefront** | `next.config.ts` rewrites `/api/:path*` and `/uploads/:path*` to the API origin defined by the build-time `API_URL` environment variable | These rewrites are compiled into `routes-manifest.json` during `next build`, so `API_URL` (the Render origin in production) must exist at build time. Whether it is set in the Vercel project is **PARTIALLY VERIFIED**. There is no `vercel.json` in this repository. `src/proxy.ts` is **not** an API proxy — it is the `next-intl` locale middleware (`/es`, `/en`). |
| **Dashboard** | `vercel.json` rewrite `/api/:path*` → Render URL | Static Angular build; all API calls are relative `/api/*`. |

> Note: the Render origin is hardcoded in the dashboard's `vercel.json`, while the Next.js project derives it from the build-time `API_URL` used by `next.config.ts`. Both couple the rewrite to the production API URL; this is documented here as the verified current state.

## 2. Dashboard operations

- **Authentication**: `POST /api/auth/login` returns a JWT delivered as an **httpOnly, SameSite, Secure** cookie (`AUTH_COOKIE_*` env vars on the API). Subsequent requests authenticate via the cookie; the Angular app never stores the token in `localStorage`.
- **Administrative surface**: routes under `/api/admin/*` (`products`, `offers`, `orders`, `customers`, `inventory`, `stats`, `search`, `audit-logs`, `contact`, `uploads`) are guarded by `authMiddleware` + `authorizeRole("admin")`.
- **Catalog management**: product create/update flows may attach images — see the upload flow below. Order management, inventory movements, and audit-log consultation are standard authenticated REST operations.

## 3. Image upload and retrieval flow

Verified end-to-end sequence:

1. **Request upload URL** — the dashboard calls `POST /api/admin/uploads/presigned` with `{ fileName, contentType }`. The endpoint requires an admin JWT and is rate-limited (`upload.routes.ts`).
2. **API signs a PUT URL** — `R2StorageProvider.getPresignedUploadUrl()` (`src/shared/storage/r2.provider.ts`) generates a SigV4 `PutObjectCommand` URL against the private Tigris bucket, valid for `UPLOAD_PRESIGN_EXPIRES_SECONDS`. No file bytes transit the API or Render.
3. **Direct browser → Tigris upload** — the browser `PUT`s the file straight to `t3.storage.dev`. (Bucket CORS must allow the dashboard origin; bucket CORS configuration was **not verified** during the audit.)
4. **Persist reference** — the API stores the object `imageKey` (e.g. `products/<uuid>/<uuid>.webp`) on the product document.
5. **Retrieval** — `resolve-product-image.ts` resolves `imageKey` → `getPresignedGetUrl()` → a SigV4 GET URL returned inside product payloads. Frontends render it directly (`<img>` / `next/image` with configured `remotePatterns`). There is **no API image proxy** in `s3` mode; the `/uploads` static route only exists when `STORAGE_PROVIDER=local`.

### Presigned GET URL semantics (expiry disambiguation)

The audit initially flagged an apparent discrepancy between a 6-hour window in code and a 7-day `X-Amz-Expires` observed in production. Source inspection resolves it — they are **two different parameters**:

| Constant | Value | Meaning |
|---|---|---|
| `PRESIGN_GET_WINDOW_SECONDS` (`r2.provider.ts:37`) | `6 * 60 * 60` (6 h) | The signature's `signingDate` is quantized to the start of a deterministic 6-hour UTC window, so repeated requests inside the same window produce the **identical URL** (cache-friendly). |
| `PRESIGN_GET_TTL_SECONDS` (`r2.provider.ts:46`) | `7 * 24 * 60 * 60` (7 days) | SigV4 `expiresIn` — the maximum validity the AWS SDK allows. This is the `X-Amz-Expires=604800` observed in the production URL. |

So: URLs are stable within a 6-hour bucket and remain valid for up to 7 days. Both values are intentional; neither is a bug.

## 4. Local development flow (for contrast)

In Docker Compose (`compose.yaml`), the same applications run locally: browsers hit the frontends on `127.0.0.1:3001/4200/4201`; each frontend proxies `/api` to `api:3000` **inside the Docker network** (`API_TARGET=http://api:3000` for Angular, nginx `proxy_pass` for the dashboard, `API_URL` for Next.js). MongoDB is the `mongo` container on the `backend` network; `STORAGE_PROVIDER=local` serves images from the `api-storage` volume via `/uploads`. The API is the only container attached to both networks, so frontends cannot resolve `mongo`. See [../ARCHITECTURE.md](../ARCHITECTURE.md).

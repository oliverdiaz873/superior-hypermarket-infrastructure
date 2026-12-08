# CI/CD Architecture

How code moves from pull request to production across the seven repositories. CI verification and deployment are distinct mechanisms and are documented separately below.

## 1. Per-repository CI (GitHub Actions)

Every application repository runs a `lint-test-build`-style workflow on `push` to `main` and on `pull_request`, using **Node.js 22** and `npm ci`:

| Repository | Workflow | Steps |
|---|---|---|
| `superior-hypermarket-api` | `backend.yml` | checkout (fetch-depth 0) → setup-node 22 → `npm ci` → lint → `format:check` → `test:coverage` → build |
| `superior-hypermarket-storefront-angular` | `angular.yml` | same pattern (lint, format check, tests, build) |
| `superior-hypermarket-storefront-next` | `next.yml` | same pattern |
| `superior-hypermarket-dashboard` | `dashboard.yml` | same pattern (pins npm 11.16.0 to match `packageManager`) |
| `superior-hypermarket-infrastructure` | `infra.yml` | path-filtered: `docker compose config --quiet` on compose/docker changes only |
| `superior-hypermarket-e2e` | `e2e.yml` | see §3 — this IS the E2E pipeline |
| `superior-hypermarket-dev-tools` | — | no CI workflow |

All workflows use `actions/checkout@v4`, `actions/setup-node@v4`, and default (read) permissions. Formatting is enforced via each repo's Prettier config (`format:check`).

## 2. Deployment

| Target | Mechanism | Status |
|---|---|---|
| Vercel (3 frontends) | GitHub integration auto-deploy on `main` | VERIFIED — deployments observed after merges; Preview Deployments per PR with protection |
| Render (API) | **Unverified** — no `render.yaml` in repo; likely Git auto-deploy or manual image deploy | PARTIALLY VERIFIED |

There is no staging pipeline: merges to `main` go directly to production.

## 3. Cross-repository E2E

The E2E harness lives in `superior-hypermarket-e2e` and tests all four applications together — it is infrastructure, not a deployed service.

### Triggers

- `push`/`pull_request` on the e2e repo itself.
- `workflow_dispatch` with inputs `consumer_repo`, `head_sha`, `head_ref`, `pr_number`.
- Consumer repos (`api`, `storefront-angular`, `storefront-next`, `dashboard`) contain `trigger-e2e.yml`, which on PR events mints a **GitHub App token** (`vars.E2E_APP_ID` + `secrets.E2E_APP_PRIVATE_KEY`, scoped to `superior-hypermarket-e2e`) and dispatches the E2E workflow with the PR's exact head SHA.

### Execution (`e2e.yml`)

1. `mongodb:7` service container (ephemeral).
2. Checkouts: e2e harness + the four app repos; for dispatched runs the API is checked out at the **exact PR head SHA** and verified with `git rev-parse HEAD`.
3. `npm ci` in each repo; Playwright chromium installed.
4. `global-setup.ts` runs the API's real `clear:seed` against isolated DB `hypermarket_e2e` (guard: refuses non-local URIs), then `helpers/seed-e2e-users.cjs` provisions the three fixture users (admin + 2 customers).
5. Playwright `webServers` spawn API (`:3000`), Next (`:3001`), Angular (`:4200`), dashboard (`:4201`) locally with `BACKEND_E2E_ENV` overrides (`STORAGE_PROVIDER=local`, test JWT secret, disabled auth rate limit).
6. Projects: `setup`, `angular-storefront`, `next-storefront`, `dashboard` — 10 spec files.
7. On dispatched runs, the job posts commit status **`e2e/17-tests`** (`pending` → `success`/`failure`) to the consumer PR via the GitHub App token.
8. On failure: Playwright HTML report and `test-results/` uploaded as artifacts (7-day retention).

Concurrency is grouped by `consumer_repo + head_sha` with `cancel-in-progress: true`. E2E never targets production URLs.

## 4. Repository boundaries

- No repository consumes another's source code; integration happens only at runtime (HTTP) and in CI (checkouts).
- `superior-hypermarket-dev-tools` orchestrates the same four apps **locally** (`up`/`down`/`status` commands) and is explicitly not a deployment or CI component.
- `superior-hypermarket-infrastructure` holds the shared Dockerfiles consumed by `compose.yaml` via `additional_contexts`/relative build contexts — the only cross-repo build dependency.

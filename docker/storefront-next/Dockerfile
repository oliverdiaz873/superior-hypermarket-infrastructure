# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build de Next.js (salida standalone en .next/standalone)
# ---------------------------------------------------------------------------
FROM node:22.23.5-bookworm-slim AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# Variables de BUILD:
# - API_URL: origen del backend para los rewrites compilados en
#   routes-manifest.json (DNS interno de la red Docker).
# - NEXT_PUBLIC_API_URL: base pública inlinada en el bundle del navegador; es
#   same-origin (`/api`) para que Next haga de proxy.
ARG API_URL=http://api:3000/api
ARG NEXT_PUBLIC_API_URL=/api
ENV API_URL=$API_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
# Solo la imagen usa la salida standalone; en local `next start` sigue vigente.
ENV NEXT_OUTPUT=standalone
ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# ---------------------------------------------------------------------------
# Runtime: servidor standalone de Next sobre Node 22, sin privilegios.
# ---------------------------------------------------------------------------
FROM node:22.23.5-bookworm-slim AS runtime
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3001
ENV HOSTNAME=0.0.0.0
WORKDIR /app

# `output: "standalone"` ya traza solo las dependencias necesarias
# (incluido sharp para next/image); no se instala nada en runtime.
COPY --from=build --chown=node:node /app/.next/standalone ./
COPY --from=build --chown=node:node /app/.next/static ./.next/static
COPY --from=build --chown=node:node /app/public ./public

USER node

EXPOSE 3001

HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=5 \
  CMD node -e "fetch('http://127.0.0.1:3001/es').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]

# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build SSR de Angular (salida: dist/pre-advanced-websites-hypermarket-angular)
# ---------------------------------------------------------------------------
FROM node:22.23.5-bookworm-slim AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---------------------------------------------------------------------------
# Runtime: servidor SSR de Angular sobre Node, sin privilegios.
# ---------------------------------------------------------------------------
FROM node:22.23.5-bookworm-slim AS runtime
ENV NODE_ENV=production
ENV PORT=4200
WORKDIR /app

# Dependencias de producción: el bundle SSR importa `xhr2` de forma dinámica.
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --from=build \
  /app/dist/pre-advanced-websites-hypermarket-angular \
  ./dist/pre-advanced-websites-hypermarket-angular

RUN chown -R node:node /app
USER node

EXPOSE 4200

HEALTHCHECK --interval=10s --timeout=5s --start-period=20s --retries=5 \
  CMD node -e "fetch('http://127.0.0.1:4200/favicon.ico').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "dist/pre-advanced-websites-hypermarket-angular/server/server.mjs"]

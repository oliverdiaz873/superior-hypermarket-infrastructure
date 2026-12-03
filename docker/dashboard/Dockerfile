# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Build de la SPA Angular (salida: dist/dashboard-websites-hypermarket/browser)
# ---------------------------------------------------------------------------
FROM node:22.23.5-bookworm-slim AS build
WORKDIR /app

# Husky no debe ejecutarse en la imagen: el contexto no incluye .git.
ENV HUSKY=0

COPY package.json package-lock.json ./

# El lockfile se generó con npm 11.16.0 (package.json → packageManager).
# El npm 10.x de la imagen base rechaza su resolución de peers, así que se
# fija la misma versión de npm antes del `npm ci`.
RUN npm install -g npm@11.16.0 && npm ci

COPY . .
RUN npm run build

# ---------------------------------------------------------------------------
# Runtime: Nginx sin privilegios, escuchando en 8080 como usuario nginx.
# ---------------------------------------------------------------------------
FROM nginxinc/nginx-unprivileged:1.29.8-alpine3.23 AS runtime

# El contexto adicional `nginx` (definido en compose.yaml) aporta nginx.conf.
COPY --from=nginx nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build --chown=nginx:nginx \
  /app/dist/dashboard-websites-hypermarket/browser \
  /usr/share/nginx/html

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=5 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/healthz || exit 1

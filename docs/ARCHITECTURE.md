# Arquitectura de Infrastructure

## Alcance

Infrastructure coordina decisiones de infraestructura sin duplicar la documentación interna de cada aplicación. Los contratos de API, componentes, pruebas unitarias y reglas de negocio permanecen en sus repositorios respectivos.

> **Alcance**: este documento describe la arquitectura de **desarrollo local** (Docker Compose). La arquitectura de **producción** — Vercel, Render, MongoDB Atlas y Tigris — está documentada en [deployment-architecture.md](architecture/deployment-architecture.md) y [production-environments.md](deployment/production-environments.md).

## Entornos

| Entorno | Objetivo | Persistencia |
|---|---|---|
| Desarrollo local | Trabajo diario | Compose completo o modo híbrido; datos no productivos |
| E2E | Validación automatizada | Base aislada `hypermarket_e2e` según la configuración existente |
| Staging | Validación integrada previa | MongoDB separado y secretos independientes |
| Producción | Servicio real | Recursos, backups y credenciales independientes |

La separación de recursos de **staging** aún requiere decisión de infraestructura. **Producción ya existe** en la nube (Vercel + Render + MongoDB Atlas + Tigris), fuera de este stack Docker; ver el alcance indicado arriba.

## Estado de implementación

El ecosistema está dockerizado en local: MongoDB, API Express, Dashboard Angular, Storefront Angular SSR y Storefront Next.js se distribuyen en dos redes bridge (`frontend` y `backend`), con healthchecks, volúmenes persistentes y puertos publicados únicamente en `127.0.0.1`. La operación básica se documenta en el [README](../README.md); la deuda técnica conocida, en [TECHNICAL-DEBT.md](TECHNICAL-DEBT.md).

Staging no está definido. Producción está definido y desplegado en la nube, pero no forma parte de la arquitectura de contenedores local descrita en este documento.

## Arquitectura de contenedores

```mermaid
flowchart TB
    host["Host: puertos publicados solo en 127.0.0.1<br/>3001 · 4200 · 4201 · 3000 · 27018"]

    subgraph frontend["red Docker: frontend"]
        next["storefront-next :3001"]
        angular["storefront-angular :4200"]
        dashboard["dashboard :4201 → :8080"]
        api["api :3000<br/>/app/storage (api-storage)"]
    end

    subgraph backend["red Docker: backend"]
        mongo[("mongo :27017<br/>mongo-data:/data/db")]
    end

    host --> next
    host --> angular
    host --> dashboard
    host --> api
    host --> mongo
    next --> api
    angular --> api
    dashboard --> api
    api --> mongo
```

Los nombres `api` y `mongo` son DNS internos de sus redes; no se usa `localhost` entre contenedores. Por configuración, solo la API consume MongoDB y el almacenamiento local. Compose define dos redes bridge con claves lógicas `frontend` y `backend` (nombres reales `superior-hypermarket-infrastructure_frontend` y `superior-hypermarket-infrastructure_backend`):

- `frontend`: `api`, `dashboard`, `storefront-angular`, `storefront-next`.
- `backend`: `api`, `mongo`.

La API es el único servicio conectado a ambas redes, de modo que los frontends no pueden resolver `mongo:27017`; el aislamiento se impone a nivel de red y no solo por configuración.

### Conexiones

| Origen | Destino | Mecanismo |
|---|---|---|
| Host | `storefront-next:3001` | `127.0.0.1:3001` |
| Host | `storefront-angular:4200` | `127.0.0.1:4200` |
| Host | `dashboard:8080` | `127.0.0.1:4201` |
| Host | `api:3000` | `127.0.0.1:3000` |
| Host | `mongo:27017` | `127.0.0.1:27018` |
| `storefront-next` | `api:3000` | rewrite `/api` y `/uploads`; `API_URL` en runtime |
| `storefront-angular` | `api:3000` | `API_TARGET=http://api:3000` |
| `dashboard` | `api:3000` | Nginx `proxy_pass` con resolver interno |
| `api` | `mongo:27017` | `mongodb://mongo:27017/hypermarket` |
| `api` | `/app/storage` | volumen `api-storage` |
| `mongo` | `/data/db` | volumen `mongo-data` |

### Puertos y healthchecks

| Servicio | Puerto host | Puerto interno | Healthcheck |
|---|---:|---:|---|
| `mongo` | 27018 | 27017 | `mongosh` → `ping` |
| `api` | 3000 | 3000 | `GET /ready` |
| `storefront-next` | 3001 | 3001 | `GET /es` |
| `storefront-angular` | 4200 | 4200 | `GET /favicon.ico` |
| `dashboard` | 4201 | 8080 | `GET /healthz` |

Los healthchecks se ejecutan cada 10 s con 5 reintentos; los timeouts y periodos de inicio varían entre 3 y 5 s y entre 10 y 30 s según el servicio.

### Volúmenes persistentes

| Volumen | Ruta | Contenido |
|---|---|---|
| `mongo-data` | `/data/db` | Base de datos de MongoDB |
| `api-storage` | `/app/storage` | Imágenes subidas por la API |

`docker compose down` conserva los volúmenes; `docker compose down -v` los elimina. La protección de datos y las advertencias sobre comandos destructivos se detallan en el [README](../README.md).

## Principios

- No copiar datos personales reales a desarrollo, E2E o staging.
- No guardar secretos en Git, imágenes, logs ni documentación.
- No usar `localhost` como dirección entre contenedores; usar nombres de servicio internamente.
- Mantener URLs públicas separadas de URLs privadas servidor-servidor.
- Usar volúmenes persistentes para MongoDB y almacenamiento local no productivo.
- Añadir healthchecks antes de declarar un servicio listo.

## Componentes y estado

- MongoDB 7 con volumen persistente y healthcheck — implementado.
- API Express con configuración explícita por entorno, almacenamiento y healthcheck — implementado.
- Dashboard Angular servido por Nginx sin privilegios — implementado.
- Storefront Angular con SSR en Node — implementado.
- Storefront Next.js en modo standalone — implementado y validado.
- E2E como consumidor del entorno, no como servicio de runtime.
- Dev Tools como herramienta local, no como sustituto de un orquestador de producción.

## Decisiones pendientes

- Versión de Node.js para staging y producción (en local se usa `node:22.23.5-bookworm-slim`).
- Versión y topología de MongoDB para staging y producción.
- Proveedor de ejecución y estrategia de despliegue.
- Separación de composiciones de desarrollo, staging y producción.
- Gestión de secretos y rotación.
- Dominio, TLS y CORS por entorno.
- S3/R2 frente a volumen local para imágenes.
- Política de backups, retención y restauración.
- Observabilidad, logs y monitoreo de recursos.
- Adaptación de E2E a entornos explícitos y aislados.
- Necesidad futura de almacenamiento compartido para múltiples réplicas.


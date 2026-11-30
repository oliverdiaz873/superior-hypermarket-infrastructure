# superior-hypermarket-infrastructure

Repositorio independiente para documentar y, progresivamente, definir la infraestructura del ecosistema Hipermercado Superior.

## Propósito

Este repositorio será la fuente de verdad para arquitectura de infraestructura, contenerización, redes, persistencia, observabilidad y despliegues. No contiene lógica de negocio ni sustituye a los repositorios de aplicaciones o pruebas.

## Responsabilidades

- Documentar la arquitectura compartida y las decisiones de infraestructura.
- Incorporar Dockerfiles y Compose en fases posteriores, cuando sean aprobados.
- Definir configuración por entorno sin almacenar secretos.
- Documentar persistencia, healthchecks, backups y operación.
- Mantener separadas las necesidades de desarrollo local, E2E, staging y producción.

## Relación con los repositorios

| Repositorio | Responsabilidad |
|---|---|
| `superior-hypermarket-api` | API Express, negocio, MongoDB y almacenamiento |
| `superior-hypermarket-storefront-angular` | Storefront público Angular |
| `superior-hypermarket-storefront-next` | Storefront público Next.js |
| `superior-hypermarket-dashboard` | Dashboard administrativo Angular |
| `superior-hypermarket-e2e` | Orquestación y pruebas E2E con Playwright |
| `superior-hypermarket-dev-tools` | Herramientas de desarrollo local |
| `superior-hypermarket-infrastructure` | Documentación y futura contenerización |

Estos repositorios permanecen independientes. Infrastructure no se convierte en monorepo ni modifica su código fuente.

## Arquitectura actual

```text
Angular Storefront :4200 ─┐
Next.js Storefront :3001 ─┼──> API Express :3000 ───> MongoDB :27017
Dashboard :4201 ──────────┘              └──> S3/R2 o almacenamiento local

E2E Playwright valida el ecosistema de forma independiente.
Dev Tools ayuda a iniciar servicios locales y no es runtime de producción.
```

## Tecnologías conocidas

- Node.js, TypeScript y Express.
- MongoDB mediante Mongoose.
- Angular y Next.js/React.
- Playwright para E2E.
- S3/R2 o almacenamiento local para imágenes, según entorno.
- Docker y Docker Compose: planificados, todavía no implementados en este repositorio.

## Plan de Docker

1. Fijar versiones de runtime y contratos de variables de entorno.
2. Contenerizar API y MongoDB con persistencia y healthchecks.
3. Contenerizar Next.js, Angular y Dashboard para ejecución de producción.
4. Añadir una composición de desarrollo/staging separada de producción.
5. Adaptar E2E para consumir entornos explícitos y aislados.

No existen todavía Dockerfiles ni archivos Compose. No se deben asumir nombres de imágenes, proveedores, dominios ni secretos.

## Desarrollo local y producción

El desarrollo actual usa procesos Node/Angular/Next y MongoDB local, coordinados opcionalmente por `superior-hypermarket-dev-tools`. La infraestructura futura deberá mantener esa experiencia separada de las imágenes y configuraciones de producción.

Las decisiones pendientes incluyen proveedor de hosting, topología de MongoDB, estrategia de secretos, dominio público, almacenamiento de imágenes, backups y observabilidad.

## Documentación

- [Arquitectura y decisiones](docs/ARCHITECTURE.md)

## Licencia

Este proyecto se distribuye bajo [MIT License](LICENSE).


# superior-hypermarket-infrastructure

Repositorio independiente para documentar y, progresivamente, definir la infraestructura del ecosistema Hipermercado Superior.

## Propósito

Este repositorio será la fuente de verdad para arquitectura de infraestructura, contenerización, redes, persistencia, observabilidad y despliegues. No contiene lógica de negocio ni sustituye a los repositorios de aplicaciones o pruebas.

## Responsabilidades

- Documentar la arquitectura compartida y las decisiones de infraestructura.
- Mantener Dockerfiles y Compose, incorporando servicios por etapas aprobadas.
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
| `superior-hypermarket-infrastructure` | Documentación, contenerización y operación |

Estos repositorios permanecen independientes. Infrastructure no se convierte en monorepo ni modifica su código fuente.

## Arquitectura actual

```text
Host (solo loopback)                 Red Docker "hypermarket"
127.0.0.1:3001  ──► storefront-next :3001 ─┐
127.0.0.1:4200  ──► storefront-angular :4200 ┼──► api :3000 ──► mongo :27017
127.0.0.1:4201  ──► dashboard :8080 ────────┘        │           (mongo-data)
127.0.0.1:3000  ──► api :3000                       └──► /app/storage
127.0.0.1:27018 ──► mongo :27017                          (api-storage)
```

| Servicio | Puerto host | Puerto interno | Persistencia |
|---|---:|---:|---|
| MongoDB | 27018 | 27017 | `mongo-data:/data/db` |
| API Express | 3000 | 3000 | `api-storage:/app/storage` |
| Storefront Next.js | 3001 | 3001 | — |
| Storefront Angular SSR | 4200 | 4200 | — |
| Dashboard Angular | 4201 | 8080 | — |

Todos los puertos publicados están vinculados a `127.0.0.1`. Los tres frontends consumen la API por mismo origen (`/api`, `/uploads`); por configuración, la API es el único servicio que utiliza MongoDB y el volumen de almacenamiento. La red `hypermarket` es compartida y no impone ese aislamiento a nivel de red. El detalle de conexiones y healthchecks está en [ARCHITECTURE.md](docs/ARCHITECTURE.md).

La red se declara en Compose con la clave lógica `hypermarket`; su nombre real es `superior-hypermarket-infrastructure_hypermarket`.

E2E Playwright y Dev Tools se ejecutan fuera de Docker por diseño.

## Tecnologías conocidas

- Node.js, TypeScript y Express.
- MongoDB mediante Mongoose.
- Angular y Next.js/React.
- Playwright para E2E.
- S3-compatible (Tigris en producción) o almacenamiento local para imágenes, según entorno.
- Docker y Docker Compose: cinco servicios contenerizados y validados en local.

## Estado de Dockerización

**Completado en local:**

- MongoDB, API Express, Dashboard Angular, Storefront Angular SSR y Storefront Next.js contenerizados.
- Red Docker `hypermarket`, healthchecks y volúmenes persistentes.
- Puertos publicados únicamente en `127.0.0.1`.
- Validados red interna, SSR, `/api`, `/uploads` y healthchecks.

**Pendiente de decisión o de etapas posteriores:**

- Separar las composiciones de desarrollo, staging y producción.
- TLS, dominio público, gestión de secretos y observabilidad.
- Política formal de backups y restauración.
- Evaluar S3/R2 frente al volumen local de imágenes.
- Adaptar E2E a entornos explícitos y aislados.

No se asumen proveedores, dominios ni secretos. El estado técnico y las decisiones abiertas se mantienen en [ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Desarrollo local y producción

Hay dos modos de trabajo:

- **Compose completo:** los cinco servicios se ejecutan en Docker con `docker compose up -d`.
- **Híbrido:** API y MongoDB en Compose y frontends con Node/Angular/Next, coordinados opcionalmente por `superior-hypermarket-dev-tools`.

**Producción ya existe en la nube** — no forma parte de este stack Docker: los tres frontends están en Vercel, la API en Render, los datos en MongoDB Atlas y las imágenes en Tigris. Este repositorio documenta esa arquitectura en [docs/architecture/deployment-architecture.md](docs/architecture/deployment-architecture.md) y el detalle por entorno en [docs/deployment/production-environments.md](docs/deployment/production-environments.md). Lo que sigue pendiente de decisión es la separación de composiciones Docker para staging.

## Operación básica

Antes de iniciar el entorno por primera vez:

1. Copia la plantilla de variables de entorno:
   ```powershell
   Copy-Item .env.docker.example .env.docker.local
   ```
2. Edita `.env.docker.local` y sustituye `JWT_SECRET=REPLACE_WITH_A_LOCAL_SECRET` por un secreto local seguro.
3. No versiones ni compartas `.env.docker.local` (está excluido en `.gitignore`).

```powershell
docker compose up -d
docker compose ps
docker compose logs -f api
docker compose logs -f mongo
docker inspect <container>
docker compose down
```

- `Up` indica que el proceso principal está en ejecución; `Healthy` indica que su healthcheck pasa. Un contenedor `Up` puede no estar sirviendo correctamente, y `unhealthy` no reinicia el contenedor por sí solo.
- `docker compose up -d` crea o recrea únicamente los servicios cuyos contenedores, imagen o configuración cambiaron, y puede provocar una interrupción temporal de esos servicios.
- `mongo-data` almacena la base de datos y `api-storage` las imágenes subidas. `docker compose down` conserva ambos volúmenes.
- `docker compose down -v` elimina los volúmenes nombrados declarados en Compose. `docker volume rm` borra un volumen concreto y `docker volume prune -a` puede eliminar volúmenes no usados. `docker system prune` sin opciones no toca volúmenes; `--volumes` poda volúmenes anónimos, no los nombrados del proyecto.
- **Precaución:** no ejecutar operaciones destructivas sin comprobar antes `docker compose ps` y `docker volume ls`, y sin saber qué datos contienen `mongo-data` y `api-storage`. No usar `down -v` sin autorización explícita y backup.

## Entorno verificado

**Requisitos del entorno Windows del proyecto:** Windows con virtualización habilitada y Docker Desktop con Docker Compose. Docker Desktop para Windows puede usar WSL2 o Hyper-V como backend; WSL2 es el backend empleado en el equipo validado, no un requisito universal. Las versiones concretas pueden variar según el equipo.

**Equipo donde se validó (no son requisitos universales):**

- Docker CLI y Engine 29.10.1 a través de Docker Desktop, con contexto `desktop-linux`.
- WSL 3.0.5.0 y kernel 6.18.58.1; el Engine reporta `6.18.58.1-microsoft-standard-WSL2`.
- Distro `docker-desktop` en ejecución y `Ubuntu` instalada pero detenida; Ubuntu no es necesario para Docker Desktop.
- `systeminfo` detecta un hipervisor activo. `VirtualizationFirmwareEnabled=False` en WMI no debe interpretarse aisladamente como virtualización deshabilitada cuando el hipervisor ya funciona.

## Documentación

### Producción

![Diagrama de arquitectura de despliegue del ecosistema Hipermercado Superior](docs/architecture/deployment-architecture.svg)

[Abrir el diagrama a tamaño completo](docs/architecture/deployment-architecture.svg)

- [Arquitectura de despliegue](docs/architecture/deployment-architecture.md) — inventario de producción, URLs verificadas y responsabilidades por plataforma
- [Flujo de datos](docs/architecture/data-flow.md) — peticiones, autenticación, subida y entrega de imágenes
- [Seguridad y red](docs/architecture/security-and-networking.md) — controles verificados y ajustes no verificados
- [Entornos de producción](docs/deployment/production-environments.md) — despliegues, variables de entorno (solo nombres) y limitaciones conocidas
- [CI/CD](docs/deployment/ci-cd.md) — workflows, despliegues y orquestación E2E entre repositorios

### Desarrollo local

- [Arquitectura y decisiones](docs/ARCHITECTURE.md)
- [Deuda técnica conocida](docs/TECHNICAL-DEBT.md)

## Licencia

Este proyecto se distribuye bajo [MIT License](LICENSE).


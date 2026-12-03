# Deuda técnica conocida

## Alcance

Este documento registra la deuda técnica de infraestructura del ecosistema Hipermercado Superior: Docker Compose, configuración de contenedores, seguridad del runtime local, reproducibilidad del entorno, y automatización y validación en CI/CD.

La deuda específica de la API (dependencias, toolchain de pruebas, Mongoose y contratos) se documenta en el repositorio `superior-hypermarket-api`. La deuda de producción y despliegue de los storefronts se registra en `superior-hypermarket-api/docs/F5-FINAL-AUDIT.md` (§3 y §4). Aquí no se duplican contratos, configuración ni secretos; cuando un hallazgo pertenece a otro repositorio, se referencia.

## Estado de referencia

Estado verificado en la auditoría del Apunte 3/5 (solo lectura), con la comprobación de versionado añadida por la auditoría del Apunte 5/5:

| Comprobación | Estado |
|---|---|
| Servicios definidos en Compose | 5: `mongo`, `api`, `dashboard`, `storefront-angular`, `storefront-next` |
| Contenedores en ejecución | 5 en estado `healthy` |
| Puertos publicados | Todos en `127.0.0.1` |
| Usuario de las imágenes de aplicación | API, Angular y Next: `node`; Dashboard: UID `101` |
| Validación de Compose | `docker compose config --quiet` con código de salida 0 |
| Versionado de los archivos Docker | No: `compose.yaml`, `docker/`, `.env.docker.example` y los `.dockerignore` de las aplicaciones están sin seguimiento |
| Pruebas, build y lint de la API | Última medición registrada en el repositorio de la API; no revalidada en esta auditoría |
| Vulnerabilidades de dependencias de producción | 0 según la última medición de la API; no revalidada en esta auditoría |

Las cifras de pruebas y vulnerabilidades pertenecen a la API y deben confirmarse en su repositorio antes de usarlas como estado vigente. Esta auditoría no volvió a ejecutar la suite ni un análisis de dependencias. La auditoría del Apunte 4/5 añadió los hallazgos de backup, recuperación y ciclo de vida, y no revalidó esas cifras. La auditoría del Apunte 5/5 añadió los hallazgos de reproducibilidad y validación; no ejecutó Docker ni pruebas.

Según la última medición registrada en el repositorio de la API, el `coverageThreshold` está en la raíz de la configuración de Jest, se aplica al agregado de `src/modules/audit/` y conserva los umbrales 90/85/90/90 para statements, branches, functions y lines. Su detalle y mantenimiento corresponden al repositorio de la API.

## Deuda específica de la API

Los siguientes pendientes no son de infraestructura y se corrigen en `superior-hypermarket-api`. Se mantienen aquí solo como contexto para no atribuirlos a Docker ni duplicar su detalle de implementación.

### 1. Vulnerabilidades moderadas en dependencias de desarrollo

- Última medición registrada: 18 vulnerabilidades moderadas, exclusivamente en dependencias de desarrollo.
- La auditoría de dependencias de producción reporta cero vulnerabilidades.
- La imagen runtime de la API instala únicamente dependencias de producción.
- No afecta al funcionamiento ni a la seguridad de la imagen desplegada.

**Acción prevista:** abordar en una actualización separada de toolchain, revisando lockfile, pruebas, build y lint en el repositorio de la API.

### 2. Advertencia de `isolatedModules` de ts-jest

- Es una advertencia de configuración de la herramienta de pruebas.
- No afecta al build, al runtime ni a la imagen Docker.
- No modifica el contrato de la API ni el resultado de las pruebas.

**Acción prevista:** corregir junto con una revisión de la configuración de Jest/ts-jest, en un cambio independiente del repositorio de la API.

### 3. Deprecaciones de Mongoose: opción `new`

- Mongoose advierte sobre el uso de la opción `new` en `findOneAndUpdate` y `findOneAndReplace`.
- Es una advertencia de deprecación; la funcionalidad actual sigue operando.
- No bloquea la dockerización ni requiere cambios de infraestructura.

**Acción prevista:** migrar a `returnDocument: 'after'` en un cambio separado del repositorio de la API, con pruebas que validen el mismo comportamiento.

## Hallazgos de Docker Compose, seguridad y configuración

### 1. MongoDB sin autenticación

- **Evidencia:** `compose.yaml` no define `MONGO_INITDB_ROOT_USERNAME` ni `MONGO_INITDB_ROOT_PASSWORD`; el contenedor arranca con `mongod` sin `--auth`; la cadena de conexión no incluye credenciales.
- **Impacto:** cualquier proceso del host con acceso a `127.0.0.1:27018`, o cualquier contenedor de la red `hypermarket`, puede leer y escribir la base sin autenticarse. En un equipo local de un solo usuario el riesgo está acotado por el loopback; fuera de ese escenario es crítico.
- **Mitigación actual:** el puerto está publicado solo en `127.0.0.1`.
- **Acción:** habilitar autenticación, actualizar `MONGODB_URI`, scripts de backup/restore y dev-tools. No se implementa en esta auditoría.
- **Prioridad:** P1 antes de compartir el entorno; P2 antes de staging/producción.

### 2. Red compartida sin aislamiento efectivo

- **Evidencia:** los cinco servicios usan la misma red `hypermarket`. La documentación afirmaba que la API era la única que accedía a MongoDB; la configuración lógica es cierta, pero la red no impone ese aislamiento.
- **Impacto:** los frontends pueden resolver `mongo:27017` aunque no lo usen. Un frontend comprometido tendría una ruta de red directa a la base, lo que amplía el impacto de una vulnerabilidad en la interfaz.
- **Mitigación actual:** separación lógica por configuración; no hay separación de red.
- **Acción:** separar la red compartida en dos redes: `frontend` con la API y los tres frontends, y `backend` con la API y MongoDB. La API debe conectarse a ambas redes; MongoDB debe conectarse únicamente a `backend`. Esta arquitectura conserva la comunicación de los frontends con la API, pero limita su conectividad directa con MongoDB. La corrección documental se aplicó en README y ARCHITECTURE; la separación de red queda pendiente.
- **Prioridad:** P1 antes de compartir el entorno; P2 antes de staging/producción.

### 3. Sin límites de recursos declarados ni rotación de logs verificada

- **Evidencia:** `compose.yaml` no define `mem_limit`, `cpus`, `deploy.resources` ni `logging.options` con `max-size`/`max-file`. El `daemon.json` local tampoco define `log-driver` ni `log-opts`, pero la configuración efectiva del daemon no se verificó con `docker info` ni `docker inspect`.
- **Impacto:** si el driver efectivo es `json-file` sin límites, los logs pueden crecer sin rotación; no se afirma crecimiento indefinido porque la configuración efectiva es desconocida. Un proceso descontrolado o logs verbosos pueden consumir CPU, memoria o disco del host. Es poco probable en local; es relevante en un host compartido o en ejecución prolongada.
- **Acción:** confirmar el driver y las opciones efectivas; después, medir el consumo y añadir límites y rotación (en el servicio o en el daemon) cuando el host se comparta o se despliegue.
- **Prioridad:** P1 si se comparte el entorno; P2 en staging/producción.

### 4. Sin hardening adicional de contenedores

- **Evidencia:** `docker inspect` muestra `Privileged=false`, `ReadonlyRootfs=false`, `CapAdd=null`, `CapDrop=null` y `SecurityOpt=null`. Las imágenes de aplicación ya ejecutan como usuario no root.
- **Impacto:** el contenedor conserva las capabilities por defecto y un sistema de archivos raíz escribible. No es una vulnerabilidad explotable por sí sola, pero reduce la defensa en profundidad.
- **Acción:** empezar por `security_opt: no-new-privileges:true` y `cap_drop: ALL`; evaluar `read_only` con `tmpfs` para las rutas temporales. Probar en un entorno de prueba antes de aplicarlo.
- **Prioridad:** P2 antes de staging/producción.

### 5. Validación insuficiente de secretos JWT de ejemplo

- **Evidencia:** `.env.docker.example` documenta un placeholder para `JWT_SECRET`; `superior-hypermarket-api/src/config/validation.ts` solo comprueba que el valor no esté vacío, por lo que un placeholder no vacío pasaría la validación en producción.
- **Impacto:** un entorno nuevo copiado de la plantilla podría arrancar en producción con un secreto conocido.
- **Acción:** en `superior-hypermarket-api`, rechazar placeholders conocidos cuando `NODE_ENV=production`. No se modifica aquí.
- **Prioridad:** P1 antes de compartir el entorno; P2 antes de producción.

### 6. Variables de entorno y secretos sin gestión específica para producción

- **Evidencia:** la API usa `env_file`; los frontends usan `environment`; no hay sección `secrets:` ni un gestor externo. `docker inspect` puede mostrar las variables de entorno.
- **Impacto:** es aceptable en local; en producción no hay rotación, auditoría ni separación fuerte por entorno.
- **Acción:** definir Docker Compose Secrets o un gestor externo, rotación y archivos por entorno. Mantener el archivo de variables local fuera de Git.
- **Prioridad:** P2 antes de staging/producción.

### 7. Usuario del sistema operativo de MongoDB no verificado

- **Evidencia:** `compose.yaml` no define `user:` para `mongo`; la imagen `mongo:7.0.41-jammy` no se inspeccionó y no se dispone de `docker inspect` ni `docker exec` en esta auditoría.
- **Impacto:** no se puede confirmar si `mongod` se ejecuta como `mongodb` o como root. El usuario del sistema operativo es un control distinto del usuario de autenticación de MongoDB, que no existe (ver hallazgo 1).
- **Acción:** verificar con `docker inspect --format '{{.Config.User}}'` y `docker exec <contenedor> id`; si corresponde, fijar `user:` explícito.
- **Prioridad:** P3.

## Reproducibilidad y control de versiones

La auditoría del Apunte 5/5 revisó el estado de Git, el procedimiento de arranque y la validación E2E. Los hallazgos siguientes afectan la posibilidad de reconstruir el entorno desde un clon limpio. No se ejecutó Docker ni se modificó la configuración.

### 1. El entorno Docker no está versionado

- **Evidencia:** `superior-hypermarket-infrastructure` tiene un solo commit (`ea56d70`) que incluye únicamente `.gitignore`, `LICENSE`, `README.md` y `docs/ARCHITECTURE.md`. `git status` muestra `?? compose.yaml`, `?? docker/` y `?? .env.docker.example`; además, `README.md`, `docs/ARCHITECTURE.md` y `.gitignore` están modificados pero no commiteados (`M`). En los cuatro repositorios de aplicación, `.dockerignore` también está sin seguimiento (`?? .dockerignore`); `git ls-files` no devuelve ningún `.dockerignore`, y los únicos archivos de entorno versionados son `.env.example` y `.env.test`. La API conserva además un `.env` local.
- **Impacto:** un clon limpio no contiene Compose, Dockerfiles ni `.dockerignore`, y tampoco la versión local de `README.md` y `docs/ARCHITECTURE.md`. No se puede reconstruir el entorno con los comandos documentados y se pierde la revisión mediante `git diff`. Al faltar `.dockerignore`, los builds con `COPY . .` de Angular, Next y Dashboard incluirían `node_modules`, `.git` y cualquier `.env` presente; Next tiene un `.env.local` local que hoy queda excluido por un archivo no versionado. El README local afirma que el entorno está «completado en local», pero ese estado no está en Git; el README comprometido todavía describe Docker como «planificado, todavía no implementado».
- **Acción:** revisar con `git status` y `git diff`, y añadir al control de versiones `compose.yaml`, `docker/`, `.env.docker.example` y los `.dockerignore` de las aplicaciones. Incluir en el mismo commit la negación `!.env.docker.example` de `.gitignore`, que hoy tampoco está versionada. Mantener `.env.docker.local` y los `.env` locales fuera de Git. No se ejecuta en esta auditoría.
- **Prioridad:** P1 antes de que otra persona clone el repositorio o reconstruya el entorno en otra máquina.

### 2. El procedimiento de arranque no documenta el archivo de entorno requerido

- **Evidencia:** `compose.yaml:23-24` declara `env_file: .env.docker.local` para la API. En el árbol de trabajo local, `README.md:88` y `README.md:100` indican `docker compose up -d`; el README comprometido no contiene ese procedimiento. Ni el README ni `docs/ARCHITECTURE.md` mencionan `.env.docker.local` ni el paso de copiar `.env.docker.example`; la única instrucción está en la primera línea de `.env.docker.example`, que no está versionado (hallazgo 1).
- **Impacto:** en un clon limpio, `docker compose up -d` falla porque el archivo de entorno requerido no existe (deducido del contrato de `env_file` de Compose; no se ejecutó). El procedimiento documentado no es ejecutable de principio a fin y el onboarding depende de conocer un archivo no versionado.
- **Acción:** documentar en el README el paso previo de copiar `.env.docker.example` a `.env.docker.local`, los valores que deben sustituirse y la prohibición de versionarlo; enlazar la plantilla desde la sección de operación. No se modifica en esta auditoría.
- **Prioridad:** P1 antes de que otra persona clone el repositorio; P2 si el entorno sigue siendo de un solo equipo.

### 3. Versión de Node no unificada entre imagen, CI y desarrollo local

- **Evidencia:** los cuatro Dockerfiles usan `node:22.23.5-bookworm-slim`; los workflows de API, Angular, Next, Dashboard y E2E usan `node-version: 22`, que resuelve a la última revisión disponible de esa major. Solo API y Dashboard tienen `.nvmrc` con `22`; Angular, Next y E2E no declaran `.nvmrc` ni `engines`. API y dev-tools declaran `engines.node >= 22`.
- **Impacto:** CI y desarrollo local pueden ejecutar una revisión de Node distinta de la imagen. No hay evidencia de un fallo actual, pero una diferencia de patch puede producir resultados distintos entre la validación y el runtime. Es una brecha de reproducibilidad, no un bloqueo.
- **Acción:** alinear CI con `22.23.5` o con el contenido de `.nvmrc`; añadir `.nvmrc` o `engines` a Angular, Next y E2E; documentar la versión soportada. No se implementa aquí.
- **Prioridad:** P3.

## Backup, recuperación y ciclo de vida

Estos hallazgos afectan la capacidad de recuperar datos y de detener servicios sin pérdidas. En producción, la ausencia de backups verificados es un riesgo directo de pérdida de datos; en el entorno local es una mejora pendiente que no impide el uso diario. La prioridad indica cuándo se convierten en requisito; no son una urgencia inmediata mientras el stack siga siendo local y de un solo usuario.

### 1. El backup del host no apunta al MongoDB de Compose

- **Evidencia:** `superior-hypermarket-api/.env` define `MONGODB_URI=mongodb://localhost:27017/hypermarket` y `BACKUP_DIR=backups`; `scripts/backup.ts` usa `MONGODB_BACKUP_URI || MONGODB_URI`; `compose.yaml` publica MongoDB en `127.0.0.1:27018:27017`. En el host auditado, `27017` corresponde a un `mongod` local y `27018` al backend de Docker.
- **Impacto:** `npm run backup` en el host respalda la instancia local, no la base del entorno Compose. Un restore posterior puede aplicar datos de otra instancia.
- **Acción:** definir `MONGODB_BACKUP_URI=mongodb://127.0.0.1:27018/hypermarket` para respaldar el entorno Compose, o ejecutar el backup dentro de la red. Documentar cuál es la base objetivo.
- **Prioridad:** P1 antes de usar el backup como mecanismo de recuperación.

### 2. El procedimiento de backup no es ejecutable con la configuración actual

- **Evidencia:** `scripts/backup.ts` y `scripts/restore.ts` viven fuera de `src/`; `tsconfig.json` solo incluye `src/**/*`; la imagen runtime copia `dist` y ejecuta `npm ci --omit=dev`; `tsx` es una dependencia de desarrollo y no se instalan MongoDB Database Tools. `dotenv` solo carga `.env`; `.env.docker.local` no se carga automáticamente y su URI `mongo:27017` no resuelve desde el host. En el host auditado, `mongodump` y `mongorestore` no están en `PATH` (sí `mongosh`).
- **Impacto:** el backup no puede ejecutarse ni dentro de la imagen runtime ni, en el estado comprobado, desde el host. Requiere instalar herramientas o crear un contenedor de utilidades que no existe.
- **Acción:** definir un camino operativo único (host con Database Tools o contenedor de herramientas), cargar explícitamente el archivo de entorno y documentar los requisitos.
- **Prioridad:** P1 antes de usar el backup como mecanismo de recuperación.

### 3. Los backups no cubren los archivos ni un destino persistente

- **Evidencia:** `scripts/backup.ts` solo ejecuta `mongodump`; no empaqueta `STORAGE_LOCAL_DIR` ni el volumen `api-storage`. `compose.yaml` declara `api-storage:/app/storage`. `BACKUP_DIR` no está montado como volumen: desde el host el archivo queda en el repositorio, pero dentro de un contenedor resolvería a `/app/backups`, fuera de los volúmenes declarados.
- **Impacto:** restaurar solo MongoDB deja `imageKey` apuntando a archivos inexistentes; restaurar solo los archivos deja objetos huérfanos. Un backup escrito en la capa escribible no sobrevive a la recreación del contenedor.
- **Acción:** incluir `api-storage` en el conjunto de backup y montar un volumen para `BACKUP_DIR` si se ejecuta en contenedor. Distinguir en la documentación el backup desde el host del backup dentro de un contenedor.
- **Prioridad:** P1.

### 4. Restauración sin garantías de reemplazo ni de consistencia

- **Evidencia:** `scripts/restore.ts` ejecuta `mongorestore --uri ... --archive ... --gzip`, sin `--drop`; `scripts/backup.ts` no usa `--oplog`. El mensaje del script afirma que la restauración «reemplazará los datos actuales».
- **Impacto:** sin `--drop`, `mongorestore` inserta los documentos del archivo y no elimina los posteriores al backup; puede fallar por `_id` duplicados y dejar un estado mezclado. Sin `--oplog` —no aplicable a una instancia standalone— el volcado no es una instantánea atómica. La advertencia no describe el comportamiento real.
- **Acción:** restaurar en una base nueva, validar y cambiar la conexión de forma controlada. Si se usa `--drop`, hacerlo solo en una base aislada y con autorización explícita. Reservar `--oplog` para replica set y corregir el mensaje del script.
- **Prioridad:** P1 para el procedimiento; P2 para automatizar la validación.

### 5. Sin programación, retención, copia externa ni pruebas de restauración

- **Evidencia:** `PRODUCTION-DATA-PROTECTION.md` recomienda programar con cron o Task Scheduler y guardar los respaldos fuera del host. No hay workflow con `schedule:` para backups, ni política de retención, ni copia externa, ni prueba de restauración. Los tests encontrados con «restore» son de soft-delete, no de backup.
- **Impacto:** la política existe solo como recomendación; no hay evidencia de que un backup se ejecute ni de que sea restaurable.
- **Acción:** programar, definir retención y destino externo, y añadir una prueba periódica con fecha y resultado.
- **Prioridad:** P1 antes de considerar el entorno recuperable.

### 6. Readiness y healthchecks no cubren el flujo completo

- **Evidencia:** `superior-hypermarket-api/src/shared/health/health.ts` implementa `isMongoReady()` comparando `mongoose.connection.readyState === 1`; `/ready` no ejecuta un ping. Los healthchecks de Dashboard (`/healthz`), Angular (`/favicon.ico`) y Next (`/es`) no consultan la API.
- **Impacto:** un MongoDB colgado puede seguir apareciendo `ready` hasta que Mongoose detecte la caída; los frontends pueden estar `healthy` con la API caída. El estado de Compose no refleja la disponibilidad del flujo completo.
- **Acción:** valorar un ping con timeout en readiness y healthchecks dedicados en los frontends. No usar el readiness como liveness si se migra a un orquestador.
- **Prioridad:** P2.

### 7. Angular SSR no maneja SIGTERM

- **Evidencia:** `superior-hypermarket-storefront-angular/server.ts` solo llama a `server.listen`; no registra `SIGTERM` ni `SIGINT`. `compose.yaml` no define `stop_grace_period`.
- **Impacto:** `docker stop` puede cortar renderizados en curso; el tiempo de gracia predeterminado es de 10 segundos.
- **Acción:** añadir cierre ordenado en `server.ts` (dejar de aceptar conexiones, cerrar el servidor y salir) y evaluar `stop_grace_period`.
- **Prioridad:** P2.

## CI/CD e imágenes

### 1. Sin construcción ni validación de imágenes en CI

- **Evidencia:** ningún workflow de los siete repositorios ejecuta `docker build` o `docker compose build`. El E2E arranca las aplicaciones con `npm run dev`, `npm start` y `ng serve`, no con las imágenes.
- **Impacto:** un cambio en un Dockerfile, en `nginx.conf` o en el contexto de build puede romper la imagen sin que CI lo detecte. El E2E valida el código fuente, no el runtime real.
- **Acción:** añadir un job mínimo que construya la API y al menos un frontend; opcionalmente, un smoke test contra `docker compose up`.
- **Prioridad:** P2 antes de publicar imágenes o de un despliegue; P1 si los Dockerfiles cambian con frecuencia.

### 2. Sin escaneo de vulnerabilidades de imágenes

- **Evidencia:** no hay Docker Scout, Trivy, Grype ni equivalente en CI.
- **Impacto:** no se conocen CVEs de las capas base; la deuda de dependencias de la API no cubre la imagen.
- **Acción:** escanear antes de publicar y definir un umbral de fallo.
- **Prioridad:** P2 antes de publicar imágenes.

### 3. Sin publicación en registry ni tags por commit

- **Evidencia:** no hay `docker push`, GHCR ni Docker Hub; las imágenes construidas localmente usan `latest`. Las imágenes base sí están fijadas por versión (`node:22.23.5-bookworm-slim`, `mongo:7.0.41-jammy`, `nginxinc/nginx-unprivileged:1.29.8-alpine3.23`).
- **Impacto:** no hay distribución reproducible entre hosts ni relación entre imagen y commit. No es un problema para un stack local de un solo host.
- **Acción:** registry y tags por commit o digest cuando exista staging/producción o múltiples hosts.
- **Prioridad:** P2 condicionada; no aplica al estado actual.

### 4. Sin validación de Compose en pipelines

- **Evidencia:** `docker compose config --quiet` se ejecutó manualmente y pasó, pero no hay workflow de infraestructura ni paso de CI que lo valide.
- **Impacto:** un error de sintaxis, de interpolación o de referencia puede llegar al despliegue manual.
- **Acción:** añadir `docker compose config --quiet` a un workflow de infraestructura; es un paso barato.
- **Prioridad:** P2/P3.

### 5. Diferencia de tag de MongoDB entre Compose y E2E

- **Evidencia:** Compose usa `mongo:7.0.41-jammy`; el servicio de MongoDB del workflow E2E usa `mongo:7`, un tag móvil.
- **Impacto:** E2E puede ejecutarse contra una versión distinta de la que se usa en local; menor reproducibilidad.
- **Acción:** alinear E2E con `mongo:7.0.41` o con el mismo digest. El cambio corresponde a `superior-hypermarket-e2e`.
- **Prioridad:** P3.

### 6. Higiene adicional de CI

- **Evidencia:** `backend.yml`, `angular.yml`, `next.yml` y `dashboard.yml` no declaran `permissions:`; las acciones se referencian por tag mayor (`actions/checkout@v4`, `actions/setup-node@v4`, etc.); Dashboard tiene `format:check` pero su workflow no lo ejecuta; Next tiene `check:i18n` pero su workflow tampoco.
- **Impacto:** el `GITHUB_TOKEN` puede tener más permisos de los necesarios según la configuración del repositorio; menor reproducibilidad de las acciones; deriva de estilo o i18n no detectada.
- **Acción:** añadir `permissions: contents: read`; fijar acciones por SHA si se busca reproducibilidad estricta; añadir los checks que faltan.
- **Prioridad:** P3. El cambio de `permissions:` es de bajo costo y puede adelantarse.

### 7. La validación E2E de PRs de frontend no usa el repositorio del PR

- **Evidencia:** los `trigger-e2e.yml` de Angular, Next y Dashboard envían `consumer_repo=${{ github.repository }}` y `head_sha=${{ github.event.pull_request.head.sha }}` (por ejemplo, Angular, líneas 31-32). El workflow `superior-hypermarket-e2e/.github/workflows/e2e.yml` usa esos valores para el commit status (líneas 73 y 192), para el checkout llamado «Checkout API @ head_sha» (líneas 79-85: `repository: ${{ inputs.consumer_repo }}`, `ref: ${{ inputs.head_sha }}`) y para un token que solo lista `superior-hypermarket-api` y `superior-hypermarket-e2e` (líneas 64-67). Los repositorios de frontend se descargan aparte, siempre desde `oliverdiaz873/...` y sin `ref` (líneas 106-123).
- **Impacto:** en un PR de Angular, Next o Dashboard, el paso de checkout de la API descarga el repositorio del frontend en la ruta de la API, y el token no tiene permiso para escribir el estado en ese repositorio. La ejecución puede fallar en el commit status o validar el árbol equivocado; no valida el SHA del frontend en su propio proyecto. El E2E no es evidencia fiable para esos PRs.
- **Acción:** separar el checkout de la API (siempre `superior-hypermarket-api`) del checkout del consumidor; pasar el repositorio y el SHA del componente que se valida; ampliar el token al repositorio consumidor o usar el token del workflow; ajustar el commit status al repositorio correcto. Corresponde a `superior-hypermarket-e2e` y a los `trigger-e2e.yml`. No se implementa aquí.
- **Prioridad:** P2; P1 si el E2E se usa como gate obligatorio de PRs de frontend.

### 8. Rutas locales hardcodeadas y falta de documentación de `E2E_REPOS_ROOT` para ejecución local

- **Evidencia:** `superior-hypermarket-e2e/config/env.ts:10-24` usa `E2E_REPOS_ROOT` si existe; si no, cae en rutas absolutas `C:/Users/dell/Desktop/...`. El README de E2E no documenta `E2E_REPOS_ROOT` para ejecución local; la variable solo aparece en `docs/ci-cd/e2e-quality-gate.md:18`, en el contexto de CI. El workflow E2E sí define `E2E_REPOS_ROOT=${{ github.workspace }}/repos`, por lo que el fallback afecta a la ejecución local.
- **Impacto:** en otra máquina o en otra ubicación del workspace, `npm run e2e` busca los repositorios en `C:/Users/dell/Desktop` y falla si no están allí. Es una dependencia de configuración local, contraria a la reproducibilidad. Además, los tres frontends usan `reuseExistingServer: true` (`playwright.config.ts:68,75,88`), un comportamiento documentado en el README de E2E (líneas 148-150); el riesgo es que una ejecución local puede reutilizar una instancia previa y validar código que no es el del cambio actual.
- **Acción:** exigir `E2E_REPOS_ROOT` o resolver los repositorios respecto de la ubicación del harness; documentar la variable para ejecución local (la referencia de CI ya existe) y el modo de ejecución; valorar `reuseExistingServer: false` o una comprobación de versión/SHA cuando se use como validación. Corresponde a `superior-hypermarket-e2e`. No se implementa aquí.
- **Prioridad:** P2 para la portabilidad; P3 si solo se usa en el equipo actual.

## Priorización

Ninguno de los hallazgos bloquea el arranque ni el uso diario del entorno local actual de un solo equipo. La prioridad indica el momento en que cada uno se convierte en requisito, no una urgencia inmediata.

| Nivel | Cuándo se activa | Hallazgos |
|---|---|---|
| **P1 — Antes de compartir el entorno o usarlo fuera del equipo local** | Entorno compartido, acceso desde otra máquina, datos reales o servicios de terceros | MongoDB sin autenticación; red compartida sin aislamiento; validación de JWT de ejemplo; secretos visibles en `env_file`; límites y logs si el entorno se comparte; backup fuera del Mongo de Compose; backup no ejecutable; backups sin archivos ni destino persistente; restauración sin reemplazo seguro; ausencia de programación, retención y pruebas; entorno Docker no versionado; arranque sin `.env.docker.local` documentado |
| **P2 — Antes de staging/producción** | Entorno desplegado, imágenes publicadas o múltiples hosts | Hardening de contenedores; gestión de secretos y rotación; construcción y validación de imágenes en CI; escaneo de vulnerabilidades; registry y tags; validación de Compose en CI; separación de composiciones; smoke test E2E contra imágenes; límites y rotación de logs; readiness sin ping real; healthchecks de frontends sin dependencia de API; SIGTERM en Angular SSR; validación E2E de PRs de frontend; portabilidad del harness E2E |
| **P3 — Mantenimiento menor** | Trabajo oportunista, sin bloqueo | Alinear `mongo` en E2E; `permissions:` en workflows; higiene del contenido de `.dockerignore`; `format:check` en Dashboard y `check:i18n` en Next; digests y SHA; usuario OS de MongoDB; correcciones de documentación; unificación de la versión de Node |

Mientras el stack siga publicado solo en `127.0.0.1` y lo use una sola persona, las acciones P1 no son obligatorias. Se vuelven necesarias en cuanto cambie cualquiera de esas condiciones.

## Referencias y no duplicación

- `superior-hypermarket-api`: deuda de dependencias, toolchain, Mongoose, contratos y validación de configuración. El detalle de implementación de los tres primeros pendientes corresponde al repositorio de la API.
- `superior-hypermarket-api/docs/F5-FINAL-AUDIT.md`: deuda de producción y despliegue de los storefronts (por ejemplo, `localhost` hardcodeado y `remotePatterns` limitado a local). No se duplica aquí.
- `superior-hypermarket-api/scripts/backup.ts` y `restore.ts`: procedimiento de backup y restauración, requisitos de herramientas y limitaciones operativas.
- `superior-hypermarket-e2e`: orquestación E2E, credenciales de prueba, tag de MongoDB del workflow, dispatch de PRs de frontend, rutas locales y validación.
- `superior-hypermarket-api`, `superior-hypermarket-storefront-angular`, `superior-hypermarket-storefront-next` y `superior-hypermarket-dashboard`: `.dockerignore`, contexto de build y versionado.
- `superior-hypermarket-infrastructure`: Compose, Dockerfiles, configuración de contenedores, pipeline de imágenes y versionado del entorno.

## Criterio de cierre

Cada hallazgo se cierra con evidencia verificable: cambio de configuración, commit verificado con `git ls-files`, ejecución de CI, informe de escaneo o prueba de humo. No se considera cerrado solo por documentación. Los cambios deben preservar los puertos en `127.0.0.1` mientras el entorno sea local y no deben introducir secretos en Git, imágenes ni logs.

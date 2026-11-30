# Arquitectura de Infrastructure

## Alcance

Infrastructure coordina decisiones de infraestructura sin duplicar la documentación interna de cada aplicación. Los contratos de API, componentes, pruebas unitarias y reglas de negocio permanecen en sus repositorios respectivos.

## Entornos

| Entorno | Objetivo | Persistencia |
|---|---|---|
| Desarrollo local | Trabajo diario | MongoDB local o Compose local; datos no productivos |
| E2E | Validación automatizada | Base aislada `hypermarket_e2e` según la configuración existente |
| Staging | Validación integrada previa | MongoDB separado y secretos independientes |
| Producción | Servicio real | Recursos, backups y credenciales independientes |

La separación concreta de recursos de staging y producción aún requiere decisión de infraestructura.

## Principios

- No copiar datos personales reales a desarrollo, E2E o staging.
- No guardar secretos en Git, imágenes, logs ni documentación.
- No usar `localhost` como dirección entre contenedores; usar nombres de servicio internamente.
- Mantener URLs públicas separadas de URLs privadas servidor-servidor.
- Usar volúmenes persistentes para MongoDB y almacenamiento local no productivo.
- Añadir healthchecks antes de declarar un servicio listo.

## Componentes previstos

- MongoDB con volumen persistente.
- API Express con configuración explícita por entorno.
- Storefront Angular y Dashboard como artefactos estáticos de producción.
- Next.js como aplicación Node de producción, sujeto a validar su modo standalone.
- E2E como consumidor del entorno, no como servicio de runtime.
- Dev Tools como herramienta local, no como sustituto de un orquestador de producción.

## Decisiones pendientes

- Versión final de Node.js por aplicación.
- Versión y topología de MongoDB para staging y producción.
- Proveedor de ejecución y estrategia de despliegue.
- Gestión de secretos y rotación.
- Dominio, TLS y CORS por entorno.
- S3/R2 frente a volumen local para imágenes.
- Política de backups, retención y restauración.
- Necesidad futura de almacenamiento compartido para múltiples réplicas.


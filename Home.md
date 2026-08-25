# Backend REST - Entrega Actividad Sumativa U2

Backend REST con FastAPI y PostgreSQL para el CRUD de la entidad `Product` («Producto»), actividad sumativa del módulo Arquitectura de Aplicaciones Web. El código fuente completo está en la rama [`main`](../tree/main) de este repositorio.

## Video de entrega (principal)

https://github.com/andresgomezgarcia01/arq-app-web-u2/releases/download/entrega-u2/Arquitectura.Aplicaciones.Web.-.U2.Video.de.entrega.mp4

Cubre: arquitectura y decisiones de diseño, recorrido de la estructura del código, y prueba en vivo del CRUD completo (`GET`, `POST`, `PUT`, `DELETE`) contra la API.

## Video complementario (opcional)

https://github.com/andresgomezgarcia01/arq-app-web-u2/releases/download/entrega-u2/Arquitectura.Aplicaciones.Web.-.U2.-.Video.complementario.opcional.mp4

Material adicional: explica el flujo de desarrollo dirigido por especificación (SDD) usado para construir el proyecto, insumo inicial, plan por fases, ciclo de features y bugs. El detalle completo de ese proceso vive en la rama [`dev-sdd`](../tree/dev-sdd).

## Resumen de la solución

| Aspecto | Decisión |
|---|---|
| Framework backend | FastAPI |
| Base de datos | PostgreSQL, instancia local vía Docker Compose |
| ORM | SQLAlchemy 2.x (estilo declarativo moderno) |
| Esquema de base de datos | Migraciones con Alembic — el ORM define el modelo, Alembic genera la tabla a partir de su metadata; sin `create_all()` y sin SQL manual |
| Arquitectura | Capas (API → Dominio → Servicio → Repositorio → Modelo), con inversión de dependencias en la persistencia: el servicio depende de una abstracción de repositorio, nunca de SQLAlchemy directamente |
| Patrones aplicados | Repository (versión ligera) + inyección de dependencias nativa de FastAPI (`Depends`); Factory y Strategy evaluados y descartados por no aportar valor en este alcance |
| Manejo de errores | Centralizado: jerarquía de excepciones de dominio traducidas a HTTP mediante exception handlers, con cuerpo de error único `{code, message}` |
| Observabilidad | Logging estructurado a stdout, con `request_id` de correlación por petición (cabecera `X-Request-ID`) |
| Cache | Redis evaluado y descartado — sin evidencia de un problema de rendimiento que lo justifique en este alcance |

La entidad `Product` («Producto»: `id`, `name`, `description`, `price`) es la única entidad del alcance. El listado (`GET /products`) además soporta paginación, filtrado y ordenación por query params — una extensión sobre el mínimo pedido por la actividad.

Cada una de estas decisiones está documentada como ADR (Architecture Decision Record) en [`docs/adr/`](../tree/main/docs/adr), con el contexto, las alternativas evaluadas y la justificación.

## Documentación completa

- [`README.md`](../blob/main/README.md) — instalación, cómo levantar el stack, comandos, variables de entorno, tests.
- [`docs/arquitectura.md`](../blob/main/docs/arquitectura.md) — visión general, diagramas (C4, componentes, capas del sistema), flujo de datos, modelo de datos.
- [`docs/api.md`](../blob/main/docs/api.md) — contrato de los endpoints y mapeo de errores.
- [`docs/adr/`](../tree/main/docs/adr) — decisiones arquitectónicas registradas.

## Estructura de ramas de este repositorio

- **`main`** (entrega): solo el código y la documentación de la aplicación, sin material de proceso.
- **`dev-sdd`**: mirror completo del desarrollo, incluido el flujo SDD (harness, specs, historial de features y bugs) para quien quiera ver el proceso completo de construcción. **Es material adicional**.

# SIGEMA — Sistema de gestión de manufactura aditiva

**Sistema web, desarrollado de punta a punta con Rust, para gestionar y programar trabajos de impresión 3D de un laboratorio universitario real.**

**Read this README in:** [English](README.md).

> Este repositorio es un **caso de estudio** sobre arquitectura, decisiones de diseño, proceso de ingeniería y aprendizajes. **No contiene código fuente ni datos del cliente.**

---

## Resumen

| | |
|---|---|
| **Cliente** | Laboratorio de Manufactura Aditiva (LMA), Departamento de Ingeniería Mecánica, Universidad de Buenos Aires (FIUBA) |
| **Contexto** | Taller de Programación I (FIUBA), segundo cuatrimestre de 2026. Equipo de cuatro personas. |
| **Lenguaje** | Rust en backend y frontend |
| **Tamaño** | 7 crates, 39 endpoints REST y 211 pruebas automatizadas (a diciembre de 2026) |
| **Proceso** | Entregas incrementales, 30 cambios de alcance documentados, matriz de trazabilidad de requisitos, registro de riesgos e integración continua |
| **Estado** | Entrega académica y defensa el 30/11/2026; release de adecuación institucional (v1.1.0) el 11/12/2026. Preparado para desplegarse en la infraestructura universitaria; pendiente la validación en su entorno de pruebas. |

## Línea de tiempo del proyecto

- **Septiembre–octubre de 2026 — Relevamiento y propuesta.** El equipo inició el proyecto, se reunió con el LMA para entender su flujo de trabajo y convirtió lo relevado en una propuesta, un alcance inicial y criterios de aceptación.
- **Octubre de 2026 — Primer incremento funcional (R1 / MVP).** Se entregaron el formulario público, la validación de archivos de modelos, las primeras estimaciones con el slicer y el modelo de tickets.
- **Noviembre de 2026 — Desarrollo iterativo y entrega académica.** Las siguientes versiones incorporaron el flujo del operador, los estados de tickets, las notificaciones por correo, la agenda de impresoras, búsqueda, historial y estadísticas. El equipo revisó los incrementos con el cliente y el equipo docente; la entrega y defensa finales se realizaron el 30/11/2026.
- **Diciembre de 2026 — Adecuación a la infraestructura FIUBA (R5).** Después de la entrega académica, el equipo adaptó la persistencia y la comunicación a PostgreSQL y REST, y completó trabajo de contenedores, SMTP, SSO, privacidad y documentación operativa. La versión 1.1.0 se entregó el 11/12/2026; quedó pendiente la validación en el entorno de pruebas de SSTIC.

## Problema

El laboratorio recibía pedidos de impresión 3D por canales informales, lo que generaba:

- **Solicitudes incompletas o inconsistentes** en material, relleno, tamaño y propósito de la pieza.
- **Falta de trazabilidad:** no había un registro único del estado de cada trabajo ni de quién había realizado cada acción.
- **Programación manual de impresoras**, sin una agenda compartida.

## Solución

Dos perfiles de usuario, dos aplicaciones separadas:

- **Solicitante (público, sin cuenta):** carga uno o más modelos 3D (STL, OBJ, 3MF), elige material y relleno por archivo, describe el propósito de la pieza y deja un correo de contacto. Antes de enviar, el sistema ejecuta el slicer **en vivo** y muestra un tiempo y peso de impresión **estimados**, aclarados como valores orientativos.
- **Operador del laboratorio (portal interno):** revisa cada ticket, analiza la pieza, la acepta o rechaza con un motivo, la agenda en una impresora y actualiza su estado hasta el retiro.

**Principio central de diseño:** la estimación automática **nunca autoriza una impresión**. Es informativa; la decisión queda en manos del operador después de una revisión técnica manual.

Funcionalidades principales:

- Solicitudes con varios archivos, cantidad de copias y estado por archivo.
- Estimación de tiempo y material con PrusaSlicer, incluida la validación de que la pieza entre en una impresora.
- Ciclo del ticket: *Nuevo → En revisión → Aceptado / Rechazado → Agendado → Imprimiendo → Finalizado*.
- Agenda por impresora con bloques movibles y posibilidad de indicar equipos fuera de servicio.
- Notificaciones automáticas por correo en hitos relevantes.
- Autenticación de operadores con Google SSO restringido al dominio institucional y registro de auditoría.
- Identificadores únicos para tickets e historial de cambios.

## Capturas del sistema

Todas las capturas usan **datos ficticios de demostración**.

### Flujo de solicitud pública

El solicitante informa sus datos de contacto y el propósito de impresión; luego configura cada archivo de modelo de manera independiente.

![Formulario público con datos del solicitante y propósito de impresión](img/public-request-form.png)

![Configuración de material, relleno y copias por archivo](img/public-request-file-configuration.png)

### Flujo del operador

El portal interno reúne el estado del ticket, los datos del solicitante, la información de los archivos y el registro del operador.

![Vista del operador con el ticket y su estado actual](img/operator-ticket-overview.png)

![Detalle de los archivos y campos de registro de impresión](img/operator-ticket-print-details.png)

### Agenda y autenticación

![Selección de un turno en la agenda semanal de una impresora](img/printer-agenda-slot-selection.png)

![Ingreso al portal de operadores con Google SSO](img/google-sso-login.png)

## Arquitectura

Tres procesos desplegables y crates compartidos en un único workspace de Cargo:

```mermaid
flowchart LR
  R[Solicitante] -->|HTTPS| PUB[sigema-public<br/>Leptos SSR]
  O[Operador del laboratorio] -->|red interna| INT[sigema-internal<br/>Leptos SSR]
  PUB -->|REST/JSON| BE[sigema-backend<br/>API /api/v1]
  INT -->|REST/JSON| BE
  INT -.->|OIDC| G[Google SSO]
  BE -.->|JWKS| G
  BE -->|SQL| DB[(PostgreSQL)]
  BE -->|CLI| SL[PrusaSlicer]
  BE -->|SMTP| M[Servidor de correo]
```

| Crate | Responsabilidad |
|---|---|
| `sigema-public` | Formulario de solicitud, expuesto a internet |
| `sigema-internal` | Portal de operadores, solo para la red interna |
| `sigema-backend` | Lógica de negocio, base de datos, slicer, correo y autenticación |
| `sigema-protocol` | Tipos y DTO compartidos entre procesos |
| `sigema-client` | Cliente HTTP del backend, usado por ambos portales |
| `sigema-slicer` | Integración con PrusaSlicer |
| `sigema-log` | Logging compartido |

La separación entre los portales público e interno reduce la superficie expuesta a internet y mantiene las herramientas de operación dentro de la red de la universidad.

Esta es una vista simplificada. [`docs/architecture/C4.md`](docs/architecture/C4.md) contiene los diagramas C4 de contexto y contenedores y el flujo de envío; [`docs/architecture/data-model.md`](docs/architecture/data-model.md) incluye el modelo entidad-relación y sus decisiones de diseño.

## Atributos de calidad

| Atributo | Cómo lo aborda el diseño |
|---|---|
| **Seguridad** | Separación entre portales público e interno; acceso de operadores limitado al dominio Google institucional; acciones registradas en una auditoría |
| **Corrección** | Las estimaciones no autorizan impresiones; el slicer valida que cada pieza entre en la impresora antes de enviar la solicitud |
| **Desplegabilidad** | Containerización con Docker Compose; endpoint `/health` para monitoreo externo; migraciones SQL versionadas |
| **Mantenibilidad** | Workspace de crates pequeños; un crate de protocolo compartido como fuente única de DTO; decisiones registradas en ADR |
| **Verificabilidad** | 211 pruebas automatizadas, incluidas pruebas de integración contra la base y el binario real del slicer |

## Decisiones de diseño

Las decisiones significativas están registradas como ADR (contexto, alternativas, decisión y consecuencias) en [`docs/adr/`](docs/adr/).

| ADR | Decisión | Principal motivación |
|---|---|---|
| [0001](docs/adr/0001-rest-api-instead-of-custom-protocol.md) | Migrar del **protocolo TCP propio** a una **API REST/JSON sobre HTTP** | Requisitos del coloquio para desplegar en la infraestructura universitaria (SSTIC): HTTP/REST detrás de un proxy inverso |
| [0002](docs/adr/0002-synchronous-backend.md) | Backend **sincrónico** con pool de threads; asincronía solo en los portales web | Concurrencia explícita y operaciones bloqueantes de base de datos y slicer; el pool acota el uso de recursos |
| [0003](docs/adr/0003-postgresql.md) | Migrar de **SQLite embebido** a **PostgreSQL externo** | Requisitos institucionales de persistencia en PostgreSQL |
| [0004](docs/adr/0004-live-slicing.md) | Ejecutar **PrusaSlicer por CLI** en vivo al solicitar | El cliente quería que el solicitante pudiera corregir problemas de inmediato; referencia de unos 15 segundos |
| [0005](docs/adr/0005-google-sso-for-operators.md) | Reemplazar usuario y contraseña propios por **Google SSO** | Requisitos de FIUBA: SSO en el dominio institucional y no administrar credenciales propias |

### Evolución del runtime

Tres etapas en dos meses, cada una motivada por una restricción concreta:

| Etapa | Backend | Persistencia | Comunicación entre portales y backend |
|---|---|---|---|
| Hasta fines de octubre de 2026 | Asíncrono (Tokio, `sqlx`) | SQLite embebido | Protocolo TCP propio |
| Desde el 29/10/2026 | **Sincrónico:** pool de 8 threads (configurable); cada thread posee su conexión SQLite | SQLite, 12 migraciones incrementales | Protocolo propio; el cliente bloqueante se invoca desde los portales asíncronos mediante `spawn_blocking` |
| Diciembre de 2026 | El mismo modelo de 8 workers; pool compartido de conexiones a **PostgreSQL**, una conexión por solicitud | PostgreSQL externo, migración base única | **REST/JSON sobre HTTP**; `reqwest` asíncrono reemplaza al cliente bloqueante y elimina el puente `spawn_blocking` |

Dos detalles de Rust influyeron en el diseño. Primero, `rusqlite::Connection` es `Send`, pero no `Sync`; por eso el compilador impedía compartir una conexión entre threads y se adoptó el modelo de una conexión por worker. Segundo, cada handler se ejecuta dentro de `catch_unwind`: si ocurre un panic, se registra y se responde con 500 sin detener el worker. Para quienes vienen de Java/Spring: es comparable a un pool fijo como el de Tomcat, un pool de conexiones como HikariCP y una frontera de excepciones a nivel de controller, con el borrow checker aplicando las reglas de concurrencia en compilación.

**La migración de ADR-0001 fue la más instructiva.** SIGEMA empezó con un protocolo propio sobre TCP. Cuando el coloquio definió los requisitos de despliegue institucional (02/12/2026), el equipo migró a REST/JSON sobre HTTP y, en paralelo, de SQLite a PostgreSQL en unos diez días, después de la entrega principal. El costo fue rehacer la capa de comunicación; el beneficio, poder desplegar, monitorear y operar el servicio con herramientas estándar de la universidad.

## Stack tecnológico

| Área | Tecnología |
|---|---|
| Lenguaje | Rust (workspace de Cargo) |
| Frontend | Leptos (renderizado del lado del servidor) sobre Axum y Tokio |
| Backend | API REST/JSON (`tiny_http`), sincrónica, con pool de threads |
| Base de datos | PostgreSQL y migraciones SQL versionadas |
| Correo | `lettre` (SMTP); Mailpit en desarrollo |
| Autenticación | Google OIDC y validación de tokens con `jsonwebtoken` |
| Laminado | PrusaSlicer (incluido en la imagen del backend) |
| Contenedores | Docker y Docker Compose |
| CI | GitHub Actions: build, tests y clippy en cada cambio |

## Proceso de ingeniería

Requisitos → decisiones → verificación, todo documentado:

- **Desarrollo ágil e incremental:** historias de usuario y tareas en Trello, dailys, seguimiento semanal con el equipo docente y demos de cada incremento con el cliente (primero el MVP y luego releases sucesivos).
- **Minutas** de las reuniones con el cliente, con acuerdos y temas abiertos.
- **Matriz de trazabilidad** que vincula cada requisito del cliente con funcionalidades y pruebas.
- **Registro de cambios de alcance:** 30 cambios, cada uno con motivo e impacto.
- **Registro de riesgos** y plan de proyecto (Gantt) contrastado con el avance real.
- **Ramas y pull requests**, integración continua en cada cambio y pruebas automatizadas desarrolladas junto con el código (prácticas de TDD).
- **Control de calidad local** (`scripts/build.sh`): formato, compilación, pruebas y clippy con advertencias como errores.

Muestra anonimizada: [`docs/process/scope-change-log-sample.md`](docs/process/scope-change-log-sample.md).

## Mi contribución

> Proyecto grupal de cuatro personas. Estas son las partes que desarrollé y de las que me hice responsable.

Participé en distintas etapas, desde las primeras reuniones de relevamiento con el laboratorio hasta la documentación de despliegue para la infraestructura universitaria. Mi foco estuvo en conectar requerimientos con implementación: mantuve la trazabilidad de un alcance cambiante y trabajé en autenticación y búsqueda, con pruebas para caminos de error.

**Requerimientos y seguimiento del proyecto**

- Documenté las reuniones de relevamiento y los acuerdos del cliente; mantuve actualizados la matriz de trazabilidad, el cronograma con seguimiento de desvíos, el registro de riesgos y el registro de cambios de alcance.
- Hice explícitos los motivos, impactos y decisiones de cada cambio para distinguir lo acordado, lo implementado y lo que seguía abierto.

**Funcionalidades implementadas**

- **Búsqueda e historial de tickets, de punta a punta.** Filtros por período, texto libre, estado y operador responsable, desde los tipos de protocolo y la consulta de backend hasta la pantalla de historial. La búsqueda ignora tildes en español (“Pérez” encuentra “Perez” y viceversa) y tiene pruebas para filtros, rangos de fechas inválidos y caracteres especiales.
- **Google SSO para operadores.** Validación de ID tokens de Google en el backend (firma, claims, dominio institucional y nonce), flujo de ingreso OIDC y callback reforzado en el portal interno, allowlist de operadores sin contraseñas locales y bootstrap del primer administrador. Las pruebas cubren rechazos, casos límite y el flujo completo. Las fallas del endpoint de tokens de Google se informan como indisponibilidad del servicio, no como credenciales rechazadas.
- **Correos de notificación de tickets.** Avisos de aprobación, rechazo y finalización sobre la outbox de correo del equipo, con pruebas automatizadas de los mensajes generados.
- **Documentación de despliegue.** Guía operativa para la infraestructura universitaria y registros de trazabilidad para el release institucional.

**Qué demuestra este trabajo:** puedo hacerme cargo de una funcionalidad desde la conversación con el cliente hasta la prueba que verifica su comportamiento, considerando también los caminos de error y la documentación.

## Aprendizajes

1. **El despliegue es un requisito de primera clase.** Un diseño correcto en abstracto puede no ajustarse a la infraestructura real.
2. **Rust influye en el diseño.** Ownership y borrowing obligan a definir quién posee cada dato, algo que Java/Spring suele ocultar detrás del contenedor de DI y el recolector de basura.
3. **Que los requisitos cambien con un cliente real es normal.** Las minutas, la trazabilidad y el registro de cambios convierten esos cambios en decisiones explícitas, en vez de sorpresas.
4. **Integrar una herramienta externa en un flujo interactivo requiere controlar tiempo y fallos.** Ejecutar el slicer en vivo obliga a pensar en timeouts, archivos temporales y mensajes de error útiles.

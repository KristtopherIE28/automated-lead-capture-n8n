# Automated Lead Capture with n8n

**A self-hosted workflow for receiving, validating, deduplicating, storing, and notifying new leads.**

[Español](#español) · [English](#english)

**Project resources:** [Architecture](docs/ARCHITECTURE.md) · [Test plan and evidence](docs/TESTING.md) · [Security](SECURITY.md) · [n8n workflow](workflow/Automated_Lead_Capture_Main_Workflow.json) · [Postman collection](postman/Automated_Lead_Capture_API_Tests.postman_collection.json)

---

## Español

### Resumen

Automated Lead Capture es un proyecto de automatización construido con **n8n**, **n8n Data Tables**, **Telegram** y **Postman**. Expone un Webhook HTTP `POST` protegido mediante autenticación por encabezado. Recibe contactos en JSON, valida y normaliza sus campos, comprueba si el correo ya existe, almacena los contactos nuevos y envía una notificación por Telegram.

El repositorio contiene exportaciones públicas saneadas del workflow y de la colección de pruebas. Los archivos originales de exportación y las credenciales privadas no forman parte de este repositorio.

### Funcionalidades

- Autenticación mediante el encabezado `x-lead-capture-key`.
- Validación del cuerpo JSON y de cuatro campos obligatorios: `full_name`, `email`, `service` y `message`.
- Normalización del correo: eliminación de espacios externos y conversión a minúsculas para la comparación.
- Detección de contactos duplicados mediante `email_normalized`.
- Registro de contactos en n8n Data Tables.
- Fecha de recepción ISO 8601 en la zona horaria `America/Caracas`.
- Notificación por Telegram con escape de caracteres HTML y límites de longitud por campo.
- Ramas de manejo de errores independientes para almacenamiento y notificación.
- Pruebas automatizadas de API mediante Postman.

### Arquitectura

El flujo de validación inicia dos comprobaciones independientes sobre la tabla `leads`: una identifica duplicados y la otra permite continuar únicamente cuando el correo no existe.

```mermaid
flowchart TD
    Client["Cliente HTTP / Postman"] -->|"POST + x-lead-capture-key"| Webhook["Webhook · Header Auth"]
    Webhook --> Validate["Validate & Normalize Lead"]
    Validate --> Decision{"Is Lead Valid?"}
    Decision -->|"Inválido"| Invalid["Respond 400 · Validation Error"]
    Decision -->|"Válido"| CheckExisting["Check Existing Lead"]
    Decision -->|"Válido"| CheckNew["Check New Lead"]
    CheckExisting -->|"Correo existente"| Duplicate["Respond 409 · Duplicate Lead"]
    CheckNew -->|"Correo no existente"| Prepare["Prepare Lead for Insert"]
    Prepare --> Insert["Insert New Lead"]
    Insert -->|"Error de almacenamiento"| StorageError["Respond 502 · Storage Error"]
    Insert -->|"Inserción correcta"| Telegram["Send Lead Notification"]
    Telegram -->|"Envío correcto"| Sent["Respond 201 · notification_status = sent"]
    Telegram -->|"Error de notificación"| Failed["Respond 201 · notification_status = failed"]
```

Vista del workflow importado para la validación pública:

![Vista general del workflow de n8n](docs/images/01-workflow-overview.png)

Consulta [la descripción técnica de arquitectura y flujo de datos](docs/ARCHITECTURE.md).

### Tecnologías

- **n8n 2.46.6** — orquestación del workflow (versión utilizada durante la validación del proyecto).
- **n8n Data Tables** — almacenamiento de leads.
- **Telegram Bot API** — notificaciones.
- **Postman Collection v2.1** — solicitudes y aserciones automatizadas.
- **Docker Desktop + WSL2** — entorno local utilizado durante el desarrollo.

### Esquema de datos

La tabla `leads` utiliza ocho campos de negocio de tipo texto:

| Campo | Propósito |
|---|---|
| `received_at` | Fecha y hora de recepción en ISO 8601. |
| `full_name` | Nombre del contacto. |
| `email` | Correo recibido, después de quitar espacios externos. |
| `email_normalized` | Correo en minúsculas utilizado para deduplicación. |
| `service` | Servicio de interés. |
| `message` | Mensaje del contacto. |
| `source` | Origen del registro (`webhook`). |
| `status` | Estado inicial (`new`). |

n8n administra además campos de sistema como `id`, `createdAt` y `updatedAt`.

### Respuestas HTTP

| Código | Situación | Respuesta/efecto |
|---|---|---|
| `201` | Contacto almacenado y Telegram enviado | `success: true`, `notification_status: sent`. |
| `201` | Contacto almacenado, pero Telegram falló | `success: true`, `notification_status: failed`. |
| `400` | Cuerpo o campos inválidos | Se devuelve `is_valid: false` y los errores de validación. |
| `403` | Encabezado de autenticación ausente o incorrecto | La solicitud se rechaza antes de ejecutar el flujo. |
| `404` | Método HTTP no registrado para el Webhook | El endpoint está configurado para `POST`. |
| `409` | Correo ya registrado | `error: duplicate_lead`; no se inserta otro registro. |
| `502` | Fallo al insertar en Data Tables | `error: storage_error`; no se envía la notificación. |

### Evidencias visuales

Las siguientes capturas documentan el workflow, las respuestas HTTP, los errores controlados, el almacenamiento y las notificaciones. La matriz completa de pruebas y las limitaciones de cada evidencia se encuentran en [docs/TESTING.md](docs/TESTING.md).

**Workflow y resultados de Postman**

![Workflow completo](docs/images/01-workflow-overview.png)

![Resumen de estados HTTP de las once solicitudes](docs/images/16-postman-http-status-overview.png)

**Manejo de errores**

| Fallo de almacenamiento — T06 | Fallo de Telegram — T07 |
|---|---|
| ![T06: HTTP 502 y cinco aserciones superadas](docs/images/11-postman-t06-storage-error-test-results.png) | ![T07: HTTP 201, notificación fallida y cinco aserciones superadas](docs/images/12-postman-t07-telegram-error-test-results.png) |

**Almacenamiento y notificaciones**

| Registros en Data Tables | Notificaciones recibidas |
|---|---|
| ![Data Table de validación, primera vista](docs/images/13-data-table-public-validation-columns-1.png) | ![Ejemplos de notificaciones de Telegram](docs/images/15-telegram-notification-examples.png) |

La segunda vista de columnas de la Data Table está disponible en [docs/images/14-data-table-public-validation-columns-2.png](docs/images/14-data-table-public-validation-columns-2.png).

### Estructura del repositorio

```text
.
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── workflow/
│   └── Automated_Lead_Capture_Main_Workflow.json
├── postman/
│   └── Automated_Lead_Capture_API_Tests.postman_collection.json
└── docs/
    ├── ARCHITECTURE.md
    ├── TESTING.md
    └── images/
        └── (evidencias visuales del proyecto)
```

### Requisitos previos

- Una instancia n8n accesible desde Postman.
- Acceso a n8n Data Tables.
- Un bot de Telegram y un chat donde el bot pueda enviar mensajes.
- Postman.

### Instalación y configuración

1. Importa `workflow/Automated_Lead_Capture_Main_Workflow.json` en tu proyecto de n8n.
2. En el nodo `Webhook`, define un `Path` único y conserva el método `POST` y la autenticación `Header Auth`.
3. Crea una credencial **Header Auth** con el nombre de encabezado `x-lead-capture-key` y un secreto propio. Asigna esa credencial al nodo Webhook.
4. En el mismo proyecto de n8n, crea una Data Table llamada `leads` con los ocho campos de negocio indicados arriba, todos de tipo texto.
5. En `Check Existing Lead`, `Check New Lead` e `Insert New Lead`, vuelve a seleccionar la tabla `leads` desde el selector de la interfaz. El identificador de la tabla del archivo público es deliberadamente un marcador y no corresponde a una instancia real.
6. Crea o selecciona una credencial de Telegram y asígnala a `Send Lead Notification`.
7. Sustituye `YOUR_TELEGRAM_CHAT_ID` por el identificador del chat de destino en la configuración local del nodo. No guardes ese valor en archivos públicos.
8. Guarda el workflow. Para pruebas con la URL de test, pulsa **Execute workflow** en el editor antes de enviar cada solicitud desde Postman.
9. Importa `postman/Automated_Lead_Capture_API_Tests.postman_collection.json` en Postman.
10. Crea un entorno local de Postman con estas variables:

    | Variable | Valor |
    |---|---|
    | `n8n_base_url` | URL base de tu instancia, por ejemplo `http://127.0.0.1:5678`. |
    | `webhook_path` | El mismo valor exacto del campo `Path` del nodo Webhook. |
    | `lead_capture_secret` | El mismo secreto configurado en la credencial Header Auth. Marcarlo como sensible/secret en Postman. |

11. Selecciona ese entorno y ejecuta las solicitudes individualmente siguiendo `docs/TESTING.md`.

**Importante:** el workflow exportado está inactivo y utiliza una ruta de configuración de ejemplo. Esta guía describe la preparación para pruebas locales con la Test URL; no activa ni publica el endpoint de producción.

### Resultados de validación

Se completaron dos ciclos de validación, cada uno ejecutando individualmente las once solicitudes de la colección y obteniendo **44/44 aserciones superadas en los resultados finales reportados**:

1. **Workflow original:** validación funcional durante el desarrollo del proyecto.
2. **Exportación pública:** el workflow saneado se importó como una copia independiente, con una Data Table dedicada (`leads_public_validation`), credenciales configuradas para la prueba y un entorno separado de Postman. Esta validación se realizó dentro de la misma instancia n8n utilizada durante el desarrollo; no fue una instalación nueva e independiente de n8n.

En la validación pública, los contactos de T01, T07 y T10 quedaron almacenados, por lo que la tabla de prueba terminó con tres registros. T07 almacenó el contacto, pero no entregó una notificación, como estaba previsto. T06 no insertó un registro ni generó una notificación.

Durante la primera ejecución de T10 en el workflow original hubo una interrupción transitoria de conexión con Telegram. El reintento aislado del nodo fue satisfactorio y una repetición completa de T10 con un correo nuevo superó sus cinco aserciones. La incidencia y su resolución se conservan en `docs/TESTING.md`.

La colección pública adapta T05 para utilizar el mismo correo de T01, enviado con mayúsculas y espacios externos, de modo que la prueba de duplicados sea reproducible en una instalación recién configurada.

### Limitaciones conocidas y mejoras futuras

- La deduplicación utiliza una consulta seguida de una inserción. No es una operación atómica; solicitudes simultáneas para el mismo correo podrían superar la comprobación en una condición de carrera.
- La validación del correo utiliza una expresión regular pragmática, no una validación completa de todos los casos definidos por estándares de correo.
- La autenticación Header Auth no sustituye controles de abuso, límites de solicitudes ni protección contra spam.
- La notificación de Telegram no tiene una cola persistente ni una política de reintentos automatizada.
- Antes de un despliegue público se necesitan HTTPS, gestión segura de secretos, política de privacidad/retención de datos, controles de abuso, monitoreo y pruebas adicionales.
- La validación de las exportaciones públicas se realizó en un workflow separado dentro de la misma instancia n8n, no en una instancia completamente nueva. El proyecto no debe considerarse listo para producción sin las medidas adicionales indicadas.

---

### Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para conocer los términos completos.

La licencia cubre los archivos originales de este proyecto. Las herramientas, servicios, marcas y logotipos de terceros conservan sus respectivas licencias y derechos.

## English

### Overview

Automated Lead Capture is a self-hosted lead-intake automation built with **n8n**, **n8n Data Tables**, **Telegram**, and **Postman**. It exposes an HTTP `POST` Webhook protected by Header Auth. Incoming JSON contacts are validated and normalized, checked for duplicates, stored when new, and reported through a Telegram notification.

This repository contains sanitized public exports of the n8n workflow and Postman collection. The original exports and private credentials are kept outside the repository.

### Main features

- Header authentication through the `x-lead-capture-key` request header.
- JSON-body validation and four required string fields: `full_name`, `email`, `service`, and `message`.
- Email normalization by trimming surrounding whitespace and converting the address to lowercase for duplicate comparison.
- Duplicate detection using `email_normalized`.
- Lead storage in n8n Data Tables.
- ISO 8601 receipt timestamp using the `America/Caracas` time zone.
- Telegram notifications with HTML escaping and per-field length limits.
- Separate error-handling paths for storage failures and notification failures.
- Automated API tests with Postman.

### Architecture

The valid output of `Is Lead Valid?` branches to two independent Data Table checks. `Check Existing Lead` detects an existing normalized email and routes duplicates to HTTP 409. `Check New Lead` independently allows only a non-existing email to continue to preparation and insertion. The checks are not chained.

```mermaid
flowchart TD
    Client["HTTP client / Postman"] -->|"POST + x-lead-capture-key"| Webhook["Webhook · Header Auth"]
    Webhook --> Validate["Validate & Normalize Lead"]
    Validate --> Decision{"Is Lead Valid?"}
    Decision -->|"Invalid"| Invalid["Respond 400 · Validation Error"]
    Decision -->|"Valid"| CheckExisting["Check Existing Lead"]
    Decision -->|"Valid"| CheckNew["Check New Lead"]
    CheckExisting -->|"Email exists"| Duplicate["Respond 409 · Duplicate Lead"]
    CheckNew -->|"Email does not exist"| Prepare["Prepare Lead for Insert"]
    Prepare --> Insert["Insert New Lead"]
    Insert -->|"Storage error"| StorageError["Respond 502 · Storage Error"]
    Insert -->|"Insert succeeded"| Telegram["Send Lead Notification"]
    Telegram -->|"Sent"| Sent["Respond 201 · notification_status = sent"]
    Telegram -->|"Failed"| Failed["Respond 201 · notification_status = failed"]
```

![Overview of the n8n public-validation workflow](docs/images/01-workflow-overview.png)

See [the architecture and data-flow documentation](docs/ARCHITECTURE.md) for node-by-node details.

### Technologies

- **n8n 2.46.6** — workflow orchestration (the version used during project validation).
- **n8n Data Tables** — lead storage.
- **Telegram Bot API** — notifications.
- **Postman Collection v2.1** — API requests and automated assertions.
- **Docker Desktop + WSL2** — local development environment used for the project.

### Data schema

The `leads` table uses eight business fields, all stored as strings:

| Field | Purpose |
|---|---|
| `received_at` | Receipt date and time in ISO 8601 format. |
| `full_name` | Contact's name. |
| `email` | Received email after trimming surrounding whitespace. |
| `email_normalized` | Lowercase email used for duplicate detection. |
| `service` | Service the contact is interested in. |
| `message` | Contact's message. |
| `source` | Record origin (`webhook`). |
| `status` | Initial record status (`new`). |

n8n also manages system fields such as `id`, `createdAt`, and `updatedAt`.

### HTTP responses

| Code | Scenario | Response / effect |
|---|---|---|
| `201` | Lead stored and Telegram notification sent | `success: true`, `notification_status: sent`. |
| `201` | Lead stored, but Telegram notification failed | `success: true`, `notification_status: failed`. |
| `400` | Invalid JSON body or fields | Returns `is_valid: false` and validation errors. |
| `403` | Header Auth missing or incorrect | Request is rejected before the workflow executes. |
| `404` | HTTP method not registered for the Webhook | The endpoint is configured for `POST`. |
| `409` | Email already exists | `error: duplicate_lead`; no additional row is inserted. |
| `502` | Data Table insert failed | `error: storage_error`; the notification step is not called. |

### Visual evidence

The screenshots below document the workflow, HTTP responses, controlled failures, Data Table storage, and Telegram notifications. The complete test matrix and evidence notes are available in [docs/TESTING.md](docs/TESTING.md).

**Workflow and HTTP overview**

![Full n8n workflow](docs/images/01-workflow-overview.png)

![HTTP status overview for all eleven requests](docs/images/16-postman-http-status-overview.png)

**Validation and duplicate detection**

| T02 — Missing required field | T03 — Blank required field |
|---|---|
| ![T02 validation response](docs/images/04-postman-t02-missing-field-response.png) | ![T03 validation response](docs/images/05-postman-t03-empty-field-response.png) |

| T04 — Invalid email | T05 — Duplicate contact |
|---|---|
| ![T04 invalid email response](docs/images/06-postman-t04-invalid-email-response.png) | ![T05 duplicate response](docs/images/07-postman-t05-duplicate-response.png) |

**Authentication and HTTP method checks**

| T08 — Missing authentication | T09 — Incorrect authentication | T11 — Unsupported method |
|---|---|---|
| ![T08 authorization response](docs/images/08-postman-t08-missing-auth-response.png) | ![T09 authorization response](docs/images/09-postman-t09-invalid-auth-response.png) | ![T11 unsupported method response](docs/images/10-postman-t11-method-not-allowed-response.png) |

**Controlled error handling**

| T06 — Storage failure | T07 — Telegram notification failure |
|---|---|
| ![T06 HTTP 502 and five passing assertions](docs/images/11-postman-t06-storage-error-test-results.png) | ![T07 HTTP 201, failed notification status, and five passing assertions](docs/images/12-postman-t07-telegram-error-test-results.png) |

**Storage and notifications**

| Public-validation Data Table | Received Telegram notifications |
|---|---|
| ![First view of the public-validation Data Table](docs/images/13-data-table-public-validation-columns-1.png) | ![Examples of Telegram lead notifications](docs/images/15-telegram-notification-examples.png) |

The additional Data Table columns are shown in [the second table screenshot](docs/images/14-data-table-public-validation-columns-2.png). Detailed response-body captures for T01 and T10 are available as [T01 evidence](docs/images/17-postman-t01-response-detail.png) and [T10 evidence](docs/images/18-postman-t10-response-detail.png). The initial T01 response-body capture is also available [here](docs/images/02-postman-t01-response-body.png).

### Repository structure

```text
.
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── workflow/
│   └── Automated_Lead_Capture_Main_Workflow.json
├── postman/
│   └── Automated_Lead_Capture_API_Tests.postman_collection.json
└── docs/
    ├── ARCHITECTURE.md
    ├── TESTING.md
    └── images/
        └── (project screenshots and visual evidence)
```

### Prerequisites

- An n8n instance accessible from Postman.
- Access to n8n Data Tables.
- A Telegram bot and a destination chat where the bot is allowed to send messages.
- Postman.

### Installation and configuration

1. Import `workflow/Automated_Lead_Capture_Main_Workflow.json` into your n8n project as a **new workflow**. Do not overwrite an existing workflow.
2. In the `Webhook` node, define a unique `Path`; keep the HTTP method as `POST` and authentication as `Header Auth`.
3. Create a **Header Auth** credential with header name `x-lead-capture-key` and a new secret of your own. Assign it to the Webhook node.
4. In the same n8n project, create a Data Table named `leads` with the eight business fields listed above, all of type String.
5. In `Check Existing Lead`, `Check New Lead`, and `Insert New Lead`, select the newly created `leads` table through the n8n UI. The table identifier in the public export is intentionally a placeholder and does not refer to a real instance.
6. Create or select a Telegram credential and assign it to `Send Lead Notification`.
7. Replace `YOUR_TELEGRAM_CHAT_ID` with the destination chat ID in the local node configuration. Do not commit this value or include it in public files.
8. Save the workflow. When testing with the Webhook Test URL, click **Execute workflow** in the editor before sending each request from Postman.
9. Import `postman/Automated_Lead_Capture_API_Tests.postman_collection.json` into Postman.
10. Create a local Postman environment with these variables:

    | Variable | Value |
    |---|---|
    | `n8n_base_url` | Your instance base URL, for example `http://127.0.0.1:5678`. |
    | `webhook_path` | The exact same value configured in the Webhook node's `Path` field. |
    | `lead_capture_secret` | The same secret configured in the Header Auth credential. Mark this variable as sensitive/secret in Postman. |

11. Select that environment and run requests individually, following [docs/TESTING.md](docs/TESTING.md).

**Important:** the exported workflow is inactive and contains an example configuration path. These instructions describe local testing with the Test URL; they do not activate or publish a production endpoint.

### Validation results

Two validation cycles were completed. In each cycle, all eleven Postman requests were executed individually, with **44/44 assertions passing in the final results reported during the sessions**:

1. **Original development workflow:** functional validation during project development.
2. **Sanitized public export:** the sanitized workflow was imported as a separate workflow, with a dedicated Data Table (`leads_public_validation`), separately configured credentials, and a separate Postman environment. This validation took place in the same n8n instance used during development; it was not performed on a newly provisioned n8n installation.

During public-export validation, T01, T07, and T10 stored contacts, so the test table ended with three records. T07 stored the lead but did not deliver a notification, as expected. T06 did not insert a record and did not send a notification.

The first T10 run against the original workflow experienced a transient Telegram connection interruption. A standalone retry of the Telegram node succeeded, and a subsequent complete T10 request using a new email passed all five assertions. The incident and its resolution are documented in [docs/TESTING.md](docs/TESTING.md).

The public Postman collection adjusts T05 to use the same email introduced by T01, with uppercase letters and surrounding whitespace, making the duplicate test reproducible after a clean setup.

The retained screenshots provide supporting evidence for selected HTTP responses, the T06/T07 Postman Test Results panels, Data Table records, and Telegram notifications. They are not screenshots of every assertion panel for every request; the 44/44 totals are recorded from the final test results reported during the sessions.

### Known limitations and future improvements

- Duplicate detection uses a lookup followed by a separate insert. This is not atomic; concurrent requests for the same email could pass the check simultaneously and create duplicates (a race condition).
- Email validation uses a pragmatic regular expression rather than a complete implementation of every case allowed by email standards.
- Header Auth does not replace abuse prevention, request-rate limiting, or spam protection.
- Telegram notifications do not use a persistent queue or automated retry policy.
- Before public deployment, the system would need HTTPS, secure secret management, a privacy and data-retention policy, abuse controls, monitoring, and additional testing.
- The public exports were validated in a separate workflow within the same n8n instance, not in a completely new instance. This portfolio project should not be considered production-ready without the additional measures described above.

---

For implementation details, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/TESTING.md](docs/TESTING.md), and [SECURITY.md](SECURITY.md).

### License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for the complete terms.

The license covers the original project materials. Third-party tools, services, trademarks, and logos remain subject to their respective licenses and rights.

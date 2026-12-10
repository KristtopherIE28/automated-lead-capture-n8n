# Automated Lead Capture with n8n

**A self-hosted workflow for receiving, validating, deduplicating, storing, and notifying new leads.**

[Español](#español) · [English](#english)

**Project resources:** [Architecture](docs/ARCHITECTURE.md) · [Test plan](docs/TESTING.md) · [Security](SECURITY.md) · [n8n workflow](workflow/Automated_Lead_Capture_Main_Workflow.json) · [Postman collection](postman/Automated_Lead_Capture_API_Tests.postman_collection.json)

---

## Español

### Resumen

Automated Lead Capture es un proyecto de automatización construido con **n8n**, **n8n Data Tables**, **Telegram** y **Postman**. Expone un Webhook HTTP `POST` protegido mediante autenticación por encabezado. Recibe contactos en JSON, valida y normaliza sus campos, comprueba si el correo ya existe, almacena los contactos nuevos y envía una notificación por Telegram.

El repositorio contiene exportaciones públicas saneadas del workflow y de la colección de pruebas. Los archivos originales de exportación y las credenciales privadas no forman parte de este repositorio.

### Funcionalidades

- Autenticación mediante el encabezado `x-lead-capture-key`.
- Validación de cuerpo JSON y de cuatro campos obligatorios: `full_name`, `email`, `service` y `message`.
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

### Estructura del repositorio

```text
.
├── README.md
├── SECURITY.md
├── .gitignore
├── workflow/
│   └── Automated_Lead_Capture_Main_Workflow.json
├── postman/
│   └── Automated_Lead_Capture_API_Tests.postman_collection.json
└── docs/
    ├── ARCHITECTURE.md
    └── TESTING.md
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

### Resultados de validación del proyecto

En el entorno local de desarrollo se ejecutaron individualmente las 11 solicitudes de la colección. Los resultados finales reportados fueron **44 de 44 aserciones superadas**. Las pruebas incluyeron validación, duplicados, autenticación, método HTTP, almacenamiento y errores de Telegram.

Durante la primera ejecución de T10 hubo una interrupción transitoria de conexión con Telegram. El reintento aislado del nodo fue satisfactorio y una repetición de T10 con un correo nuevo superó sus cinco aserciones. La incidencia y su resolución deben conservarse como parte del historial técnico.

La exportación pública de Postman ajusta T05 para que utilice el correo introducido por T01 con mayúsculas y espacios externos. La estructura y las aserciones se revisaron, pero esta versión pública modificada **no se ha vuelto a ejecutar en una instancia independiente**.

### Limitaciones conocidas y mejoras futuras

- La deduplicación utiliza una consulta seguida de una inserción. No es una operación atómica; solicitudes simultáneas para el mismo correo podrían superar la comprobación en una condición de carrera.
- La validación del correo utiliza una expresión regular pragmática, no una validación completa de todos los casos definidos por estándares de correo.
- La autenticación Header Auth no sustituye controles de abuso, límites de solicitudes ni protección contra spam.
- La notificación de Telegram no tiene una cola persistente ni una política de reintentos automatizada.
- Antes de un despliegue público se necesitan HTTPS, gestión segura de secretos, política de privacidad/retención de datos, controles de abuso, monitoreo y pruebas adicionales.
- El proyecto fue validado en un entorno local de pruebas; no debe considerarse listo para producción sin esas medidas.

---

## English

### Overview

Automated Lead Capture is a self-hosted automation built with **n8n**, **n8n Data Tables**, **Telegram**, and **Postman**. It exposes an HTTP `POST` Webhook protected by header authentication. The workflow validates and normalizes incoming JSON contacts, checks for duplicates, stores new leads, and sends a Telegram notification.

### Architecture

The valid path starts two independent lookups against the `leads` table: one detects an existing email, while the other allows a new email to continue to storage.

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

### Main features

- Header authentication using `x-lead-capture-key`.
- Validation of the JSON body and four required string fields: `full_name`, `email`, `service`, and `message`.
- Email normalization for duplicate detection.
- Lead storage in n8n Data Tables.
- ISO 8601 receipt timestamp using `America/Caracas`.
- Telegram notifications with HTML escaping and field-length limits.
- Separate error paths for storage and notification failures.
- Automated API assertions using Postman.

### Validation evidence

The development instance completed all 11 requests individually, with **44/44 assertions passing in the final results**. The first T10 run experienced a transient Telegram connection interruption; a standalone node retry succeeded, and a subsequent T10 run with a new email passed all five assertions.

The public Postman export contains a portability adjustment to T05 so it depends on T01's test email. The public export has been structurally reviewed but has not yet been rerun against an independent n8n instance.

### Production considerations

This is a locally validated portfolio project, not a production-ready public service. The duplicate check and insert are not atomic. A public deployment would require HTTPS, abuse/rate controls, privacy and retention decisions, secure secret management, monitoring, and additional reliability testing.

See the Spanish documentation above and `docs/ARCHITECTURE.md`, `docs/TESTING.md`, and `SECURITY.md` for implementation details.

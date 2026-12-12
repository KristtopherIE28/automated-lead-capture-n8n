# Architecture and data flow

## Workflow overview

The following screenshot shows the imported public-validation workflow in the n8n editor. It is a separate workflow from the original development workflow.

![Public validation workflow overview](images/01-workflow-overview.png)

## Request contract

The Webhook accepts `POST` requests with a JSON body and the `x-lead-capture-key` header.

Required string properties:

- `full_name`
- `email`
- `service`
- `message`

The validation Code node trims the four fields, rejects missing, non-string, and blank values, applies a pragmatic email-format regular expression, and derives `email_normalized` with `toLowerCase()`.

## Workflow stages

1. **Webhook** — receives `POST` requests and enforces Header Auth.
2. **Validate & Normalize Lead** — validates the body and returns only the required normalized data; HTTP headers are not propagated to later nodes.
3. **Is Lead Valid?** — routes invalid requests to the HTTP 400 response.
4. **Check Existing Lead** — receives the valid branch and checks whether `email_normalized` already exists; if found, the workflow returns HTTP 409.
5. **Check New Lead** — receives the same valid branch independently and checks whether `email_normalized` does not exist; only a non-existing email continues to preparation and insertion.
6. **Prepare Lead for Insert** — adds `received_at`, `source=webhook`, and `status=new`.
7. **Insert New Lead** — inserts the eight business fields into the configured Data Table. Its error output routes to HTTP 502.
8. **Send Lead Notification** — formats a Telegram message, HTML-escapes user-controlled fields, and truncates long values for notification purposes only.
9. **Respond to Webhook** — returns HTTP 201 with `notification_status=sent` or `notification_status=failed`.

The two duplicate-related Data Table checks are separate operations connected to the valid output of `Is Lead Valid?`; `Check New Lead` is not chained after `Check Existing Lead`.

## Data flow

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

## Data table

The eight application fields are strings: `received_at`, `full_name`, `email`, `email_normalized`, `service`, `message`, `source`, and `status`. n8n maintains its own system columns, including `id`, `createdAt`, and `updatedAt`.

The public-export validation used a dedicated table named `leads_public_validation`. The original development workflow retained its separate `leads` table. The imported public workflow's Data Table nodes must be re-bound to a table in the target n8n project; instance-specific table IDs are not portable.

## Error semantics

- Validation failure: HTTP 400.
- Duplicate contact: HTTP 409.
- Storage failure: HTTP 502; Telegram is not called.
- Telegram failure after successful storage: HTTP 201 with `notification_status=failed`; the stored lead is retained.
- Missing or incorrect Header Auth: HTTP 403 before the workflow runs.
- Unsupported GET method against the POST Webhook: HTTP 404.

## Validation environments

Two validation cycles were completed with the eleven-request Postman collection and 44/44 final passing assertions reported for each cycle:

- The original development workflow.
- The sanitized public export imported as a separate workflow, with its own Webhook path, credentials, Postman environment, and `leads_public_validation` table.

The public-export validation ran inside the same n8n instance, not a newly provisioned n8n installation. See [the test plan and evidence index](TESTING.md).

## Reliability and concurrency

Duplicate detection is implemented as a check followed by an insert. These are separate operations and are not an atomic uniqueness constraint. Concurrent requests with the same normalized email may race. A higher-assurance implementation should use a database-level unique constraint or an atomic upsert/transaction supported by the chosen datastore.

## Privacy and execution data

The validated workflow export disables saving manual executions, successful and failed execution data, and execution progress. This reduces execution-history retention in the tested configuration, but it does not replace access control, data minimization, backups, or a documented privacy/retention policy for lead records.

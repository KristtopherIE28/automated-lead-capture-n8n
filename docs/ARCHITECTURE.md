# Architecture and data flow

## Request contract

The Webhook accepts `POST` requests with a JSON body and the `x-lead-capture-key` header.

Required string properties:

- `full_name`
- `email`
- `service`
- `message`

The validation Code node trims the four fields, rejects missing/non-string/blank values, applies a pragmatic email-format regular expression, and derives `email_normalized` with `toLowerCase()`.

## Workflow stages

1. **Webhook** — receives `POST` requests and enforces Header Auth.
2. **Validate & Normalize Lead** — validates the body and returns only the required normalized data; HTTP headers are not propagated to later nodes.
3. **Is Lead Valid?** — routes invalid requests to the HTTP 400 response.
4. **Check Existing Lead** — checks whether `email_normalized` already exists; duplicates receive HTTP 409.
5. **Check New Lead** — allows only non-existing email addresses to continue.
6. **Prepare Lead for Insert** — adds `received_at`, `source=webhook`, and `status=new`.
7. **Insert New Lead** — inserts the eight business fields into the `leads` Data Table. Its error output routes to HTTP 502.
8. **Send Lead Notification** — formats a Telegram message, HTML-escapes user-controlled fields, and truncates long values for notification purposes only.
9. **Respond to Webhook** — returns HTTP 201 with `notification_status=sent` or `notification_status=failed`.

## Data table

The eight application fields are strings: `received_at`, `full_name`, `email`, `email_normalized`, `service`, `message`, `source`, and `status`. n8n maintains its own system columns, including `id`, `createdAt`, and `updatedAt`.

## Error semantics

- Validation failure: HTTP 400.
- Duplicate contact: HTTP 409.
- Storage failure: HTTP 502; Telegram is not called.
- Telegram failure after successful storage: HTTP 201 with `notification_status=failed`; the stored lead is retained.

## Reliability and concurrency

Duplicate detection is implemented as a check followed by an insert. These are separate operations and are not an atomic uniqueness constraint. Concurrent requests with the same normalized email may race. A higher-assurance implementation should use a database-level unique constraint or an atomic upsert/transaction supported by the chosen datastore.

## Privacy and execution data

The validated workflow export disables saving manual executions, successful and failed execution data, and execution progress. This reduces execution-history retention in the tested configuration, but it does not replace access control, data minimization, backups, or a documented privacy/retention policy for lead records.

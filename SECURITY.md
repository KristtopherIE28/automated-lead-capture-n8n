# Security notes

This repository is intended for a portfolio demonstration. The public workflow and Postman collection are sanitized templates, not copies of a live production environment.

## Never commit

- Header Auth secrets or API keys.
- Telegram bot tokens.
- Private Telegram chat IDs.
- Postman environments or globals containing real values.
- n8n database files, `.n8n` user data, backups, or credential exports.
- Real lead records, personal contact data, or execution payloads.

## Before publishing changes

1. Search changed files for tokens, secrets, passwords, API keys, chat IDs, personal email addresses, private URLs, and instance-specific identifiers.
2. Inspect workflow exports before committing them; n8n exports may contain credential references and node parameters even when credential secrets are not included.
3. Keep real Postman environment files outside version control. The collection uses variables for local values.
4. Use HTTPS and appropriate abuse controls before exposing a webhook publicly.
5. Do not treat disabled execution-history saving as a complete privacy or data-retention strategy.

## Reporting

For a public portfolio project, do not include sensitive information in issue reports. Describe the affected component and provide sanitized reproduction steps instead.

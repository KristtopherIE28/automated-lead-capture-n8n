# API test plan

The Postman collection contains 11 requests and 44 assertions. The development validation was performed request by request, not by running the entire collection at once, because T06 and T07 require temporary workflow configuration changes and several positive tests create records and Telegram messages.

## Test matrix

| ID | Scenario | Expected result | Assertions |
|---|---|---|---:|
| T01 | New contact | HTTP 201, stored lead, Telegram sent | 5 |
| T02 | Required field missing | HTTP 400; missing `message` identified | 4 |
| T03 | Required field blank | HTTP 400; blank `message` identified | 4 |
| T04 | Invalid email | HTTP 400; email format error identified | 4 |
| T05 | Duplicate contact | HTTP 409; duplicate identified | 5 |
| T06 | Storage failure | HTTP 502; storage error response | 5 |
| T07 | Telegram failure | HTTP 201; stored lead; notification failed | 5 |
| T08 | Missing Header Auth | HTTP 403 | 2 |
| T09 | Incorrect Header Auth | HTTP 403 | 2 |
| T10 | Valid Header Auth | HTTP 201; stored lead; Telegram sent | 5 |
| T11 | Unsupported HTTP method | HTTP 404 for GET; POST suggested | 3 |
| **Total** | | | **44** |

## Setup

1. Import the workflow and configure its Webhook, credentials, Data Table, and Telegram Chat ID as described in the root README.
2. Import the Postman collection.
3. Create and select a local Postman environment with `n8n_base_url`, `webhook_path`, and `lead_capture_secret`.
4. Use the Webhook Test URL. Before each request that reaches the workflow, click **Execute workflow** in the n8n editor so the test webhook is registered.
5. Execute requests individually and inspect their Postman **Test Results**.

## Side effects and ordering

- T01 creates a lead and sends a Telegram notification. Use a new email address if repeating it.
- T05 depends on T01 having inserted its email. It sends that email again with uppercase letters and surrounding spaces; it should return 409 without adding another row.
- T06 requires a temporary change to `Insert New Lead`: choose **By Name** and enter a table name that does not exist. Run T06 once, then immediately restore **From list → leads** and save. Do not run T06 with the real table selected.
- T07 requires temporarily setting the Telegram Chat ID to `0`. Run T07 once, then immediately restore the real chat ID and save. T07 intentionally creates a lead but should not send a message to the real chat.
- T08 and T09 should be rejected by Header Auth before workflow execution.
- T11 uses GET against a POST-only Webhook and should not create a lead.
- T10 is a positive authentication test and creates a lead plus a Telegram notification. Use a new email address if repeating it.

Do not use Postman's Collection Runner to execute all requests indiscriminately. T06 and T07 need controlled temporary settings, and positive tests have persistent side effects.

## Reported development outcome

The final results reported for the local development instance were 44/44 passing assertions. T10 initially returned a notification failure caused by a connection that was closed unexpectedly. Re-running only the Telegram node delivered the message (`ok: true`); a subsequent complete T10 request using a new email passed 5/5.

The public collection changes T05 to reuse T01's email as its duplicate precondition. This portability adjustment was structurally reviewed but has not yet been executed against a separate clean n8n instance.

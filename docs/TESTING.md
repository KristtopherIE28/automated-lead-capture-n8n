# API test plan and validation evidence

The Postman collection contains 11 requests and 44 assertions. Requests were executed individually rather than through Postman's Collection Runner because T06 and T07 require temporary workflow configuration changes, while positive scenarios create persistent Data Table rows and Telegram messages.

## Test matrix

| ID | Scenario | Expected result | Assertions |
|---|---|---|---:|
| T01 | New contact | HTTP 201, lead stored, Telegram sent | 5 |
| T02 | Required field missing | HTTP 400; missing `message` identified | 4 |
| T03 | Required field blank | HTTP 400; blank `message` identified | 4 |
| T04 | Invalid email | HTTP 400; email format error identified | 4 |
| T05 | Duplicate contact | HTTP 409; duplicate identified | 5 |
| T06 | Storage failure | HTTP 502; storage error response | 5 |
| T07 | Telegram failure | HTTP 201; lead stored; notification failed | 5 |
| T08 | Missing Header Auth | HTTP 403 | 2 |
| T09 | Incorrect Header Auth | HTTP 403 | 2 |
| T10 | Valid Header Auth | HTTP 201; lead stored; Telegram sent | 5 |
| T11 | Unsupported HTTP method | HTTP 404 for GET; POST suggested | 3 |
| **Total** | | | **44** |

## Validation scope and environments

Two validation cycles were completed:

1. **Original development workflow.** The original `Automated Lead Capture - Main` workflow and its Postman collection were tested during development.
2. **Sanitized public export.** The public n8n workflow was imported as a separate workflow named `Automated Lead Capture - Public Validation`. It used a dedicated Data Table (`leads_public_validation`), separately configured credentials, and a separate Postman environment (`n8n - Public Export Validation`). The public workflow was validated inside the same n8n instance used for development. This was an isolated workflow/table/environment test, not a test on a newly provisioned n8n instance.

For both cycles, the final Postman results reported by the user were **44/44 passing assertions** across the eleven requests. The public-export cycle confirmed that the sanitized workflow and collection can be configured together and run without relying on the original workflow's table, path, Postman environment, or credential values.

## Final results

| ID | Original workflow | Public export validation |
|---|---:|---:|
| T01 | 5/5 | 5/5 |
| T02 | 4/4 | 4/4 |
| T03 | 4/4 | 4/4 |
| T04 | 4/4 | 4/4 |
| T05 | 5/5 | 5/5 |
| T06 | 5/5 | 5/5 |
| T07 | 5/5 | 5/5 |
| T08 | 2/2 | 2/2 |
| T09 | 2/2 | 2/2 |
| T10 | 5/5 | 5/5 |
| T11 | 3/3 | 3/3 |
| **Total** | **44/44** | **44/44** |

These totals represent the final Postman Test Results reported during the sessions. The retained screenshots provide complementary visual evidence of selected response bodies, HTTP statuses, the T06/T07 assertion panels, Data Table records, and Telegram notifications. They are not a screenshot of every assertion panel for every request.

## Setup for reproducing the public-export validation

1. Import `workflow/Automated_Lead_Capture_Main_Workflow.json` as a new workflow; do not overwrite an existing workflow.
2. Assign a unique Webhook `Path`, keep method `POST`, and configure Header Auth with a new local secret for `x-lead-capture-key`.
3. Create a Data Table in the same n8n project with eight String business columns: `received_at`, `full_name`, `email`, `email_normalized`, `service`, `message`, `source`, and `status`.
4. In `Check Existing Lead`, `Check New Lead`, and `Insert New Lead`, select the newly created table through the n8n UI.
5. Assign a Telegram credential and configure a destination Chat ID in the local workflow. Do not commit credentials or personal identifiers.
6. Import the Postman collection and create a local environment with `n8n_base_url`, `webhook_path`, and `lead_capture_secret`. Mark the secret variable as sensitive/local.
7. Select the environment. Use the Webhook Test URL and click **Execute workflow** in the editor before each request that should enter the workflow.
8. Run requests individually and inspect Postman's **Test Results**.

## Side effects, ordering, and controlled failures

- **T01** creates a lead and sends a Telegram notification. Use a new email address if repeating it.
- **T05** depends on T01 having inserted its email. The public collection uses T01's email with uppercase letters and surrounding spaces; it should return HTTP 409 without inserting another row or sending a notification.
- **T06** temporarily changes `Insert New Lead` to **By Name** and uses a table name that does not exist. It should return HTTP 502 without inserting a row or calling Telegram. Immediately restore **From list** and select the intended validation table, then save.
- **T07** temporarily sets the Telegram Chat ID to `0`. It should return HTTP 201 with `notification_status: failed`, while retaining the stored lead and sending no message to the real chat. Immediately restore the correct Chat ID and save.
- **T08** and **T09** should be rejected by Header Auth before the workflow executes.
- **T11** sends GET to a POST-only Webhook and should return HTTP 404 without inserting a row.
- **T10** is a positive authentication test and creates a lead plus a Telegram notification. Use a new email address if repeating it.

Do not use Postman's Collection Runner to execute all requests indiscriminately. T06 and T07 require controlled temporary settings, and positive requests have persistent side effects.

## Reported incident during original development validation

The first T10 run against the original workflow returned HTTP 201 with `notification_status: failed` because Telegram reported that the connection to the server had been closed unexpectedly. The lead had already been inserted. The Telegram node was then executed individually with the retained input; Telegram returned `ok: true` and a `message_id`. A subsequent complete T10 request using a new email passed all five assertions and delivered a notification. The final T10 result recorded for the original workflow is 5/5.

The public-export T10 test completed with the expected successful result. The controlled T06 and T07 settings were restored after their tests.

## Evidence index

All paths below are relative to this file. The screenshots are retained as supporting evidence; where a screenshot shows a Console response body rather than the Postman Test Results panel, it is identified accordingly.

| File | Evidence |
|---|---|
| [01-workflow-overview.png](images/01-workflow-overview.png) | Full n8n public-validation workflow canvas. |
| [02-postman-t01-response-body.png](images/02-postman-t01-response-body.png) | T01 response body showing successful storage and notification status; response-body evidence. |
| [03-postman-validation-http-statuses.png](images/03-postman-validation-http-statuses.png) | Console HTTP status overview for T02–T05. |
| [04-postman-t02-missing-field-response.png](images/04-postman-t02-missing-field-response.png) | T02 validation response body. |
| [05-postman-t03-empty-field-response.png](images/05-postman-t03-empty-field-response.png) | T03 validation response body. |
| [06-postman-t04-invalid-email-response.png](images/06-postman-t04-invalid-email-response.png) | T04 validation response body. |
| [07-postman-t05-duplicate-response.png](images/07-postman-t05-duplicate-response.png) | T05 duplicate response body. |
| [08-postman-t08-missing-auth-response.png](images/08-postman-t08-missing-auth-response.png) | T08 authorization rejection response. |
| [09-postman-t09-invalid-auth-response.png](images/09-postman-t09-invalid-auth-response.png) | T09 authorization rejection response. |
| [10-postman-t11-method-not-allowed-response.png](images/10-postman-t11-method-not-allowed-response.png) | T11 unsupported-method response. |
| [11-postman-t06-storage-error-test-results.png](images/11-postman-t06-storage-error-test-results.png) | T06 Postman Test Results panel, 5/5. |
| [12-postman-t07-telegram-error-test-results.png](images/12-postman-t07-telegram-error-test-results.png) | T07 Postman Test Results panel, 5/5. |
| [13-data-table-public-validation-columns-1.png](images/13-data-table-public-validation-columns-1.png) | Public-validation Data Table, first view of columns and records. |
| [14-data-table-public-validation-columns-2.png](images/14-data-table-public-validation-columns-2.png) | Public-validation Data Table, additional columns and records. |
| [15-telegram-notification-examples.png](images/15-telegram-notification-examples.png) | Examples of received Telegram lead notifications. |
| [16-postman-http-status-overview.png](images/16-postman-http-status-overview.png) | Console overview of all eleven HTTP responses. |
| [17-postman-t01-response-detail.png](images/17-postman-t01-response-detail.png) | T01 detailed response body from Postman Console. |
| [18-postman-t10-response-detail.png](images/18-postman-t10-response-detail.png) | T10 detailed response body from Postman Console. |

Postman Console screenshots preserve selected HTTP response information. They do not recreate the original Test Results panels for requests whose result panes were closed. The 44/44 totals above are documented from the final results reported during the test sessions.

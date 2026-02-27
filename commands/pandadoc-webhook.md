---
description: "Set up PandaDoc webhook handler endpoint with signature verification for one or all 11 event types"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# /pandadoc-webhook [event]

Set up a webhook handler endpoint with HMAC-SHA256 signature verification. Covers all 11 PandaDoc event types. If an event type is specified, generates a focused handler for just that event.

## Behavior

1. **Detect Project Stack**: Inspect the project to determine the framework:
   - **Express** — `express` in package.json
   - **Next.js** — `next` in package.json (generates API route in `app/api/` or `pages/api/`)
   - **FastAPI** — `fastapi` in requirements/pyproject
   - **Django** — `django` in requirements/pyproject
   - **Laravel** — `laravel/framework` in composer.json

2. **Webhook Endpoint Generation**: Create a POST endpoint at `/api/pandadoc/webhooks` (or framework-appropriate path) that:
   - Reads the raw request body (important: must read raw body before any JSON parsing middleware)
   - Extracts the signature from the `X-PandaDoc-Signature` header
   - Verifies the signature using HMAC-SHA256 with the shared secret
   - Parses the webhook payload
   - Routes to the appropriate event handler
   - Returns 200 OK immediately (process asynchronously if needed)

3. **Signature Verification**: Generate middleware/utility for HMAC-SHA256 verification:
   ```
   expectedSignature = HMAC-SHA256(sharedSecret, rawRequestBody)
   valid = timingSafeEqual(expectedSignature, receivedSignature)
   ```
   - Use timing-safe comparison to prevent timing attacks
   - Return 401 if signature is invalid
   - Log failed verification attempts for security monitoring

4. **Event Handlers**: Generate handler stubs for all 11 PandaDoc webhook events:

   | Event | Trigger |
   |-------|---------|
   | `document_state_change` | Any document status change |
   | `document_completed` | All recipients have signed |
   | `document_viewed` | Recipient opened the document |
   | `document_sent` | Document was sent to recipients |
   | `recipient_completed` | Individual recipient completed signing |
   | `document_creation_failed` | Document creation from template failed |
   | `document_deleted` | Document was deleted |
   | `document_updated` | Document was modified |
   | `document_voided` | Document was voided by sender |
   | `document_declined` | Recipient declined to sign |
   | `document_paid` | Payment collected via document |

5. **Webhook Payload Structure**: Each handler receives the standard payload:
   ```json
   {
     "event": "document_state_change",
     "data": {
       "id": "document-uuid",
       "name": "Document Name",
       "status": "document.completed",
       "date_created": "2026-01-15T10:30:00.000Z",
       "date_modified": "2026-01-16T14:22:00.000Z",
       "recipients": [...],
       "metadata": {...}
     }
   }
   ```

6. **Idempotency Handling**: Generate idempotency logic to handle webhook retries:
   - Extract a unique event identifier from the payload
   - Check against a processed events store (in-memory Set, Redis, or database)
   - Skip processing if the event was already handled
   - Include TTL cleanup for the processed events store

7. **Dead Letter Queue**: Generate a simple DLQ pattern for failed webhook processing:
   - Catch errors in event handlers
   - Store failed events with error details and retry count
   - Provide a retry mechanism for failed events
   - Log failures for monitoring

8. **Webhook Subscription Setup**: Generate a helper to register the webhook endpoint with PandaDoc:
   ```
   POST https://api.pandadoc.com/public/v1/webhook-subscriptions
   {
     "name": "My App Webhooks",
     "url": "https://your-domain.com/api/pandadoc/webhooks",
     "active": true,
     "events": ["document_state_change", "document_completed", ...]
   }
   ```

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `event`  | No       | Specific event type to generate handler for (e.g., `document_completed`) |

## Supported Event Arguments

```
document_state_change
document_completed
document_viewed
document_sent
recipient_completed
document_creation_failed
document_deleted
document_updated
document_voided
document_declined
document_paid
```

## Examples

```
/pandadoc-webhook
/pandadoc-webhook document_completed
/pandadoc-webhook document_state_change
```

## Output

Generate framework-appropriate files:
- Webhook route handler file
- Signature verification middleware/utility
- Event handler module with stubs for each event type
- Webhook registration helper script
- Instructions for testing locally (e.g., using ngrok)

---
description: "Generate document status tracking patterns: polling, webhook-based, and hybrid approaches with state machine and UI components"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# /pandadoc-status

Generate comprehensive document status tracking patterns including polling, webhook-based, and hybrid approaches. Includes a status state machine, retry logic, and UI status badge components.

## Behavior

1. **Detect Project Stack**: Inspect the project to determine the framework and generate appropriate code.

2. **Status State Machine**: Generate a state machine representing the PandaDoc document lifecycle:

   ```
   States:
     document.uploaded    — Document created, not yet processed
     document.draft       — Document is in draft, ready to be sent
     document.sent        — Document sent to recipients
     document.viewed      — At least one recipient has viewed
     document.waiting_approval — Document awaiting internal approval
     document.approved    — Document approved internally
     document.waiting_pay — Document awaiting payment
     document.paid        — Payment collected
     document.completed   — All recipients signed/completed
     document.voided      — Document voided by sender
     document.declined    — Recipient declined to sign
     document.error       — Document creation or processing failed

   Valid Transitions:
     uploaded  --> draft
     draft     --> sent | voided | error
     sent      --> viewed | completed | voided | declined
     viewed    --> completed | voided | declined
     waiting_approval --> approved | voided
     approved  --> sent | voided
     waiting_pay --> paid | voided | declined
     paid      --> completed | voided
     completed --> (terminal)
     voided    --> (terminal)
     declined  --> (terminal)
     error     --> (terminal)
   ```

3. **Polling Strategy**: Generate a polling-based status tracker:
   - Initial poll interval: 2 seconds for the first 30 seconds (active period)
   - Standard poll interval: 10 seconds for up to 5 minutes
   - Extended poll interval: 30 seconds for up to 1 hour
   - Maximum poll duration: configurable (default 1 hour)
   - Exponential backoff on consecutive unchanged responses
   - Automatic stop on terminal states (completed, voided, declined, error)
   - Cancel mechanism to stop polling on demand

   ```
   GET https://api.pandadoc.com/public/v1/documents/{id}
   Response: { "id": "...", "status": "document.sent", ... }
   ```

4. **Webhook-Based Tracking**: Generate webhook-based status tracking:
   - Subscribe to `document_state_change` events
   - Map webhook events to internal status updates
   - Store status history with timestamps in database/cache
   - Handle out-of-order webhook delivery gracefully
   - Fallback to polling if webhook delivery is delayed beyond threshold

5. **Hybrid Approach** (recommended): Generate a combined strategy:
   - Use webhooks as the primary notification mechanism
   - Use polling as a fallback/verification mechanism
   - Start polling only if no webhook received within configurable window (default 30 seconds)
   - Reconcile webhook status with polled status
   - Log discrepancies between webhook and polling results

6. **Retry Logic**: Generate retry utilities:
   - Retry on network errors and 5xx responses
   - Exponential backoff: 1s, 2s, 4s, 8s, 16s (max 5 retries)
   - Jitter: add random 0-1s to each retry delay
   - Circuit breaker: stop retrying after consecutive failures
   - Configurable retry predicate (which errors to retry)

7. **UI Status Badge Components**: Generate frontend components for displaying document status:

   **Status Badge Mapping**:
   | Status | Label | Color | Icon |
   |--------|-------|-------|------|
   | `document.draft` | Draft | Gray | FileEdit |
   | `document.sent` | Sent | Blue | Send |
   | `document.viewed` | Viewed | Yellow | Eye |
   | `document.waiting_approval` | Awaiting Approval | Orange | Clock |
   | `document.approved` | Approved | Teal | CheckCircle |
   | `document.waiting_pay` | Awaiting Payment | Orange | CreditCard |
   | `document.paid` | Paid | Teal | DollarSign |
   | `document.completed` | Completed | Green | CheckCircle |
   | `document.voided` | Voided | Red | XCircle |
   | `document.declined` | Declined | Red | XOctagon |
   | `document.error` | Error | Red | AlertTriangle |

   Generate components for:
   - **React**: Functional component with Tailwind CSS classes
   - **Vue**: Single-file component with scoped styles
   - **HTML/CSS**: Standalone badge with CSS classes
   - Detect which frontend framework the project uses and generate accordingly

8. **Status History**: Generate a utility to maintain a status change history:
   - Record each status change with timestamp
   - Calculate time spent in each status
   - Provide timeline view data structure
   - Export history for reporting

## Arguments

This command takes no arguments.

## Examples

```
/pandadoc-status
```

## Output

Generate the following files (adjusted for project stack):
- Status state machine module with transition validation
- Polling service with configurable intervals and backoff
- Webhook event handler for status changes (if webhooks not already set up)
- Hybrid tracker combining both approaches
- Retry utility with exponential backoff
- UI status badge component (for the detected frontend framework)
- Status history tracker with timeline support

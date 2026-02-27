# Skill: PandaDoc Webhook Handlers

## Description

Set up webhook endpoints for receiving PandaDoc events. Covers all 11 event types, HMAC-SHA256 signature verification, framework-specific handler generation (Express, Next.js, FastAPI, Laravel), idempotency handling for webhook retries, and dead letter queue for failed processing.

## When to Use

- User wants to receive real-time notifications from PandaDoc
- User asks about "webhooks", "event handlers", or "document notifications"
- User runs `/pandadoc-webhook`
- User needs to react to document state changes (completed, viewed, declined, etc.)

## Instructions

### Step 1: Webhook Event Types Reference

PandaDoc supports 11 webhook event types:

| Event | Trigger | Common Use Cases |
|-------|---------|-----------------|
| `document_state_change` | Any document status transition | Universal status tracking, audit logging |
| `document_completed` | All recipients have signed | Trigger fulfillment, send confirmations, archive |
| `document_viewed` | Recipient opened the document | Track engagement, send reminders |
| `document_sent` | Document was sent to recipients | Confirm delivery, start SLA timers |
| `recipient_completed` | Individual recipient finished signing | Multi-signer workflows, sequential notifications |
| `document_creation_failed` | Template-based creation failed | Error alerting, retry logic |
| `document_deleted` | Document was deleted | Cleanup linked records, audit logging |
| `document_updated` | Document was modified | Version tracking, sync external systems |
| `document_voided` | Sender voided the document | Cancel related processes, notify stakeholders |
| `document_declined` | Recipient declined to sign | Escalation workflows, alternative flows |
| `document_paid` | Payment collected via document | Financial reconciliation, receipt generation |

### Step 2: Webhook Payload Structure

All webhook events follow this structure:

```json
{
  "event": "document_state_change",
  "data": {
    "id": "msFYActMfJHqNTKH9pqrXa",
    "name": "Sales Agreement - Acme Corp",
    "status": "document.completed",
    "date_created": "2026-01-15T10:30:00.000Z",
    "date_modified": "2026-01-16T14:22:33.000Z",
    "expiration_date": "2026-02-15T10:30:00.000Z",
    "version": "2",
    "uuid": "msFYActMfJHqNTKH9pqrXa",
    "recipients": [
      {
        "email": "jane@acme.com",
        "first_name": "Jane",
        "last_name": "Doe",
        "role": "Client",
        "signing_order": 1,
        "has_completed": true,
        "completed_date": "2026-01-16T14:22:33.000Z"
      }
    ],
    "sent_by": {
      "email": "sender@company.com",
      "first_name": "John",
      "last_name": "Smith"
    },
    "metadata": {
      "salesforce_id": "OPP-12345"
    },
    "tags": ["sales", "auto-generated"]
  }
}
```

### Step 3: Signature Verification

PandaDoc signs webhook payloads with HMAC-SHA256 using your shared secret. The signature is sent in the `X-PandaDoc-Signature` header.

**Verification Algorithm:**
```
signature = HMAC-SHA256(shared_secret, raw_request_body)
valid = timing_safe_equal(computed_signature, received_signature)
```

**CRITICAL**: You must verify the signature against the *raw* request body (bytes), not the parsed JSON. If your framework parses the body before your verification middleware runs, you will get signature mismatches.

### Step 4: Framework-Specific Handlers

#### Express.js

```typescript
import express, { Request, Response, NextFunction } from 'express';
import crypto from 'crypto';

const app = express();

// IMPORTANT: Capture raw body for signature verification
// This must be configured BEFORE json() middleware for the webhook route
app.use('/api/pandadoc/webhooks', express.raw({ type: 'application/json' }));
app.use(express.json()); // For all other routes

// Signature verification middleware
function verifyPandaDocSignature(req: Request, res: Response, next: NextFunction) {
  const signature = req.headers['x-pandadoc-signature'] as string;
  const secret = process.env.PANDADOC_WEBHOOK_SECRET;

  if (!secret) {
    console.error('PANDADOC_WEBHOOK_SECRET is not configured');
    return res.status(500).json({ error: 'Webhook secret not configured' });
  }

  if (!signature) {
    console.warn('Webhook request missing X-PandaDoc-Signature header');
    return res.status(401).json({ error: 'Missing signature' });
  }

  const rawBody = req.body as Buffer;
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(rawBody)
    .digest('hex');

  const valid = crypto.timingSafeEqual(
    Buffer.from(signature, 'hex'),
    Buffer.from(expectedSignature, 'hex')
  );

  if (!valid) {
    console.warn('Webhook signature verification failed');
    return res.status(401).json({ error: 'Invalid signature' });
  }

  // Parse the body now that it's verified
  req.body = JSON.parse(rawBody.toString('utf-8'));
  next();
}

// Webhook endpoint
app.post('/api/pandadoc/webhooks', verifyPandaDocSignature, async (req, res) => {
  const { event, data } = req.body;

  // Acknowledge receipt immediately
  res.status(200).json({ received: true });

  // Process asynchronously
  try {
    await handleWebhookEvent(event, data);
  } catch (error) {
    console.error(`Failed to process webhook event ${event}:`, error);
    await storeInDeadLetterQueue(event, data, error);
  }
});
```

#### Next.js (App Router)

```typescript
// app/api/pandadoc/webhooks/route.ts
import { NextRequest, NextResponse } from 'next/server';
import crypto from 'crypto';

export async function POST(request: NextRequest) {
  const rawBody = await request.text();
  const signature = request.headers.get('x-pandadoc-signature');
  const secret = process.env.PANDADOC_WEBHOOK_SECRET;

  if (!secret || !signature) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(rawBody)
    .digest('hex');

  const valid = crypto.timingSafeEqual(
    Buffer.from(signature, 'hex'),
    Buffer.from(expectedSignature, 'hex')
  );

  if (!valid) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 401 });
  }

  const { event, data } = JSON.parse(rawBody);

  // Process the event
  try {
    await handleWebhookEvent(event, data);
  } catch (error) {
    console.error(`Webhook processing failed for ${event}:`, error);
    await storeInDeadLetterQueue(event, data, error);
  }

  return NextResponse.json({ received: true });
}
```

#### FastAPI

```python
# routers/pandadoc_webhooks.py
import hashlib
import hmac
from fastapi import APIRouter, Request, HTTPException
from starlette.responses import JSONResponse
import os

router = APIRouter()

async def verify_pandadoc_signature(request: Request) -> bytes:
    """Verify the webhook signature and return the raw body."""
    raw_body = await request.body()
    signature = request.headers.get("x-pandadoc-signature")
    secret = os.environ.get("PANDADOC_WEBHOOK_SECRET", "")

    if not secret or not signature:
        raise HTTPException(status_code=401, detail="Unauthorized")

    expected = hmac.new(
        secret.encode("utf-8"),
        raw_body,
        hashlib.sha256
    ).hexdigest()

    if not hmac.compare_digest(expected, signature):
        raise HTTPException(status_code=401, detail="Invalid signature")

    return raw_body

@router.post("/api/pandadoc/webhooks")
async def receive_webhook(request: Request):
    raw_body = await verify_pandadoc_signature(request)
    payload = json.loads(raw_body)
    event = payload.get("event")
    data = payload.get("data")

    try:
        await handle_webhook_event(event, data)
    except Exception as e:
        logger.error(f"Webhook processing failed for {event}: {e}")
        await store_in_dead_letter_queue(event, data, e)

    return JSONResponse({"received": True})
```

#### Laravel

```php
<?php
// app/Http/Middleware/VerifyPandaDocWebhook.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class VerifyPandaDocWebhook
{
    public function handle(Request $request, Closure $next)
    {
        $signature = $request->header('X-PandaDoc-Signature');
        $secret = config('pandadoc.webhook_secret');

        if (!$secret || !$signature) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }

        $rawBody = $request->getContent();
        $expected = hash_hmac('sha256', $rawBody, $secret);

        if (!hash_equals($expected, $signature)) {
            return response()->json(['error' => 'Invalid signature'], 401);
        }

        return $next($request);
    }
}

// app/Http/Controllers/PandaDocWebhookController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class PandaDocWebhookController extends Controller
{
    public function handle(Request $request)
    {
        $event = $request->input('event');
        $data = $request->input('data');

        // Acknowledge immediately
        // Dispatch job for async processing
        dispatch(new ProcessPandaDocWebhook($event, $data));

        return response()->json(['received' => true]);
    }
}
```

### Step 5: Event Router and Handlers

Generate an event routing system with individual handler functions:

```typescript
type WebhookEventHandler = (data: WebhookPayloadData) => Promise<void>;

const eventHandlers: Record<string, WebhookEventHandler> = {
  document_state_change: handleDocumentStateChange,
  document_completed: handleDocumentCompleted,
  document_viewed: handleDocumentViewed,
  document_sent: handleDocumentSent,
  recipient_completed: handleRecipientCompleted,
  document_creation_failed: handleDocumentCreationFailed,
  document_deleted: handleDocumentDeleted,
  document_updated: handleDocumentUpdated,
  document_voided: handleDocumentVoided,
  document_declined: handleDocumentDeclined,
  document_paid: handleDocumentPaid,
};

async function handleWebhookEvent(event: string, data: WebhookPayloadData): Promise<void> {
  const handler = eventHandlers[event];
  if (!handler) {
    console.warn(`No handler registered for event: ${event}`);
    return;
  }
  await handler(data);
}

// --- Individual Handlers ---

async function handleDocumentCompleted(data: WebhookPayloadData): Promise<void> {
  const { id, name, metadata, recipients } = data;
  console.log(`Document completed: ${name} (${id})`);

  // Example actions:
  // 1. Update your database record
  // await db.documents.update({ pandadocId: id }, { status: 'completed', completedAt: new Date() });

  // 2. Download the signed document
  // const pdf = await pandadoc.downloadDocument(id, 'pdf');
  // await storage.upload(`signed-documents/${id}.pdf`, pdf);

  // 3. Send confirmation notification
  // await notifications.send(metadata.internal_user_id, 'Document signed!');

  // 4. Trigger downstream business logic
  // await fulfillment.processSignedContract(metadata.contract_id);
}

async function handleDocumentViewed(data: WebhookPayloadData): Promise<void> {
  const { id, name } = data;
  console.log(`Document viewed: ${name} (${id})`);
  // Track engagement, cancel scheduled reminders, etc.
}

async function handleDocumentSent(data: WebhookPayloadData): Promise<void> {
  const { id, name } = data;
  console.log(`Document sent: ${name} (${id})`);
  // Start SLA timer, log audit trail, etc.
}

async function handleRecipientCompleted(data: WebhookPayloadData): Promise<void> {
  const { id, recipients } = data;
  const completedRecipient = recipients.find(r => r.has_completed);
  console.log(`Recipient ${completedRecipient?.email} completed signing on ${id}`);
  // Notify next signer in sequential signing, update progress, etc.
}

async function handleDocumentCreationFailed(data: WebhookPayloadData): Promise<void> {
  const { id, name } = data;
  console.error(`Document creation failed: ${name} (${id})`);
  // Alert team, retry creation, log failure, etc.
}

async function handleDocumentDeleted(data: WebhookPayloadData): Promise<void> {
  const { id } = data;
  console.log(`Document deleted: ${id}`);
  // Clean up linked records, update database, etc.
}

async function handleDocumentUpdated(data: WebhookPayloadData): Promise<void> {
  const { id, name, version } = data;
  console.log(`Document updated: ${name} (${id}) version ${version}`);
  // Sync changes, notify watchers, etc.
}

async function handleDocumentVoided(data: WebhookPayloadData): Promise<void> {
  const { id, name } = data;
  console.log(`Document voided: ${name} (${id})`);
  // Cancel related processes, notify recipients, update records, etc.
}

async function handleDocumentDeclined(data: WebhookPayloadData): Promise<void> {
  const { id, name } = data;
  console.log(`Document declined: ${name} (${id})`);
  // Trigger escalation, notify sender, log reason, etc.
}

async function handleDocumentPaid(data: WebhookPayloadData): Promise<void> {
  const { id, name, metadata } = data;
  console.log(`Payment collected for document: ${name} (${id})`);
  // Update financial records, generate receipt, trigger fulfillment, etc.
}

async function handleDocumentStateChange(data: WebhookPayloadData): Promise<void> {
  const { id, name, status } = data;
  console.log(`Document state change: ${name} (${id}) -> ${status}`);
  // Generic state change handler — useful for audit logging and status sync
}
```

### Step 6: Idempotency Handling

Generate idempotency logic to safely handle webhook retries:

```typescript
// In-memory store (for development / single-instance deployments)
class InMemoryIdempotencyStore {
  private processed = new Map<string, number>(); // eventKey -> timestamp
  private readonly ttlMs: number;

  constructor(ttlMs = 24 * 60 * 60 * 1000) { // Default: 24 hours
    this.ttlMs = ttlMs;
    // Cleanup expired entries every hour
    setInterval(() => this.cleanup(), 60 * 60 * 1000);
  }

  generateKey(event: string, data: WebhookPayloadData): string {
    // Combine event type, document ID, status, and version for uniqueness
    return `${event}:${data.id}:${data.status}:${data.version || ''}`;
  }

  isProcessed(key: string): boolean {
    const timestamp = this.processed.get(key);
    if (!timestamp) return false;
    if (Date.now() - timestamp > this.ttlMs) {
      this.processed.delete(key);
      return false;
    }
    return true;
  }

  markProcessed(key: string): void {
    this.processed.set(key, Date.now());
  }

  private cleanup(): void {
    const now = Date.now();
    for (const [key, timestamp] of this.processed.entries()) {
      if (now - timestamp > this.ttlMs) {
        this.processed.delete(key);
      }
    }
  }
}

// Redis store (for production / multi-instance deployments)
class RedisIdempotencyStore {
  constructor(private redis: RedisClient, private ttlSeconds = 86400) {}

  generateKey(event: string, data: WebhookPayloadData): string {
    return `pandadoc:webhook:${event}:${data.id}:${data.status}:${data.version || ''}`;
  }

  async isProcessed(key: string): Promise<boolean> {
    const exists = await this.redis.exists(key);
    return exists === 1;
  }

  async markProcessed(key: string): Promise<void> {
    await this.redis.setex(key, this.ttlSeconds, '1');
  }
}

// Usage in webhook handler
const idempotencyStore = new InMemoryIdempotencyStore();

async function handleWebhookEventIdempotent(event: string, data: WebhookPayloadData): Promise<void> {
  const key = idempotencyStore.generateKey(event, data);

  if (idempotencyStore.isProcessed(key)) {
    console.debug(`Skipping duplicate webhook: ${key}`);
    return;
  }

  await handleWebhookEvent(event, data);
  idempotencyStore.markProcessed(key);
}
```

### Step 7: Dead Letter Queue

Generate a DLQ for failed webhook processing:

```typescript
interface DeadLetterEntry {
  id: string;
  event: string;
  data: WebhookPayloadData;
  error: string;
  stack?: string;
  retryCount: number;
  maxRetries: number;
  firstFailedAt: Date;
  lastFailedAt: Date;
  nextRetryAt?: Date;
}

class WebhookDeadLetterQueue {
  private queue: DeadLetterEntry[] = [];
  private readonly maxRetries: number;

  constructor(maxRetries = 5) {
    this.maxRetries = maxRetries;
  }

  async add(event: string, data: WebhookPayloadData, error: Error): Promise<void> {
    const existing = this.queue.find(
      e => e.event === event && e.data.id === data.id && e.data.status === data.status
    );

    if (existing) {
      existing.retryCount += 1;
      existing.lastFailedAt = new Date();
      existing.error = error.message;
      existing.stack = error.stack;
      existing.nextRetryAt = this.calculateNextRetry(existing.retryCount);
    } else {
      this.queue.push({
        id: crypto.randomUUID(),
        event,
        data,
        error: error.message,
        stack: error.stack,
        retryCount: 1,
        maxRetries: this.maxRetries,
        firstFailedAt: new Date(),
        lastFailedAt: new Date(),
        nextRetryAt: this.calculateNextRetry(1),
      });
    }
  }

  async retryAll(): Promise<{ succeeded: number; failed: number }> {
    let succeeded = 0;
    let failed = 0;

    const retryable = this.queue.filter(
      e => e.retryCount < e.maxRetries && (!e.nextRetryAt || e.nextRetryAt <= new Date())
    );

    for (const entry of retryable) {
      try {
        await handleWebhookEvent(entry.event, entry.data);
        this.queue = this.queue.filter(e => e.id !== entry.id);
        succeeded++;
      } catch (error) {
        entry.retryCount++;
        entry.lastFailedAt = new Date();
        entry.error = (error as Error).message;
        entry.nextRetryAt = this.calculateNextRetry(entry.retryCount);
        failed++;
      }
    }

    return { succeeded, failed };
  }

  getEntries(): DeadLetterEntry[] {
    return [...this.queue];
  }

  getStats() {
    return {
      total: this.queue.length,
      retriable: this.queue.filter(e => e.retryCount < e.maxRetries).length,
      exhausted: this.queue.filter(e => e.retryCount >= e.maxRetries).length,
    };
  }

  private calculateNextRetry(retryCount: number): Date {
    // Exponential backoff: 1min, 5min, 15min, 1hr, 4hr
    const delays = [60, 300, 900, 3600, 14400];
    const delaySec = delays[Math.min(retryCount - 1, delays.length - 1)];
    return new Date(Date.now() + delaySec * 1000);
  }
}
```

### Step 8: Webhook Subscription Setup

Generate a helper to register webhooks with PandaDoc:

```typescript
async function registerWebhookSubscription(
  webhookUrl: string,
  events: string[] = [
    'document_state_change',
    'document_completed',
    'document_viewed',
    'document_sent',
    'recipient_completed',
    'document_creation_failed',
    'document_deleted',
    'document_updated',
    'document_voided',
    'document_declined',
    'document_paid',
  ]
): Promise<WebhookSubscription> {
  const response = await fetch('https://api.pandadoc.com/public/v1/webhook-subscriptions', {
    method: 'POST',
    headers: {
      'Authorization': `API-Key ${process.env.PANDADOC_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      name: 'Application Webhooks',
      url: webhookUrl,
      active: true,
      events,
    }),
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(`Failed to register webhook: ${JSON.stringify(error)}`);
  }

  const subscription = await response.json();
  console.log(`Webhook registered: ${subscription.uuid} -> ${webhookUrl}`);
  return subscription;
}
```

## Tool Access

This skill requires the following tools:
- **Read** — To inspect existing route structure and middleware patterns
- **Write** — To create webhook handler files
- **Edit** — To add routes and middleware to existing files
- **Bash** — To install dependencies and test endpoints
- **Glob** — To find the correct directories for route/middleware files
- **Grep** — To check for existing webhook implementations

## Guardrails

- Always verify webhook signatures before processing events
- Always return 200 OK immediately — process events asynchronously
- Never trust webhook data without verification — always validate against the API if making important decisions
- Use timing-safe comparison for signature verification to prevent timing attacks
- Capture raw request body before any JSON parsing middleware runs
- Implement idempotency — PandaDoc may retry failed deliveries
- Log all received events for debugging, but sanitize sensitive data in logs
- Configure the webhook URL with HTTPS only — PandaDoc requires it for production

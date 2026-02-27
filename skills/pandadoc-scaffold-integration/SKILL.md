# Skill: PandaDoc Integration Scaffolding

## Description

Scaffold a complete PandaDoc API integration tailored to the project's tech stack. This skill detects the project framework, installs the appropriate SDK, and generates a fully typed service layer, configuration module, route stubs, webhook middleware, and environment variable templates.

## When to Use

- User wants to add PandaDoc to their project
- User asks to "set up PandaDoc", "integrate PandaDoc", or "add document signing"
- User runs `/pandadoc-setup`
- A new project needs PandaDoc document management capabilities

## Instructions

### Step 1: Detect Project Stack

Inspect the project root to determine the framework:

**Node.js Detection:**
- Check `package.json` for dependencies:
  - `express` --> Express.js scaffold
  - `next` --> Next.js scaffold (App Router preferred, Pages Router as fallback)
  - `fastify` --> Fastify scaffold
  - `@nestjs/core` --> NestJS scaffold
- Check for `tsconfig.json` to determine TypeScript vs JavaScript
- Check lockfile to determine package manager: `package-lock.json` (npm), `yarn.lock` (yarn), `pnpm-lock.yaml` (pnpm)

**Python Detection:**
- Check `requirements.txt`, `pyproject.toml`, or `Pipfile`:
  - `fastapi` --> FastAPI scaffold
  - `django` --> Django scaffold
  - `flask` --> Flask scaffold

**PHP Detection:**
- Check `composer.json`:
  - `laravel/framework` --> Laravel scaffold

### Step 2: Install SDK

Run the appropriate install command:

```bash
# Node.js
npm install pandadoc-node-client
# or yarn add / pnpm add based on detected package manager

# Python
pip install pandadoc-python-client
# or add to requirements.txt / pyproject.toml

# PHP (community package)
composer require pandadoc/pandadoc-api
```

### Step 3: Create Configuration Module

Generate a config file that centralizes PandaDoc settings.

**Node.js/TypeScript Example** (`src/config/pandadoc.ts`):
```typescript
import PandaDocAPI from 'pandadoc-node-client';

export interface PandaDocConfig {
  apiKey: string;
  environment: 'sandbox' | 'production';
  webhookSecret: string;
  baseUrl: string;
}

export function getPandaDocConfig(): PandaDocConfig {
  const apiKey = process.env.PANDADOC_API_KEY;
  if (!apiKey) {
    throw new Error('PANDADOC_API_KEY environment variable is required');
  }

  return {
    apiKey,
    environment: (process.env.PANDADOC_ENVIRONMENT as 'sandbox' | 'production') || 'sandbox',
    webhookSecret: process.env.PANDADOC_WEBHOOK_SECRET || '',
    baseUrl: 'https://api.pandadoc.com/public/v1',
  };
}

export function createPandaDocClient(): PandaDocAPI {
  const config = getPandaDocConfig();
  return new PandaDocAPI({ apiKey: config.apiKey });
}
```

**Python Example** (`config/pandadoc.py`):
```python
import os
from dataclasses import dataclass
from pandadoc_client import ApiClient, Configuration

@dataclass
class PandaDocConfig:
    api_key: str
    environment: str
    webhook_secret: str
    base_url: str = "https://api.pandadoc.com/public/v1"

def get_pandadoc_config() -> PandaDocConfig:
    api_key = os.environ.get("PANDADOC_API_KEY")
    if not api_key:
        raise ValueError("PANDADOC_API_KEY environment variable is required")

    return PandaDocConfig(
        api_key=api_key,
        environment=os.environ.get("PANDADOC_ENVIRONMENT", "sandbox"),
        webhook_secret=os.environ.get("PANDADOC_WEBHOOK_SECRET", ""),
    )

def create_pandadoc_client() -> ApiClient:
    config = get_pandadoc_config()
    configuration = Configuration(api_key={"apiKey": f"API-Key {config.api_key}"})
    return ApiClient(configuration=configuration)
```

### Step 4: Generate Service Layer

Create a service module with typed methods for all document operations.

**Required Methods:**

| Method | HTTP | Endpoint | Description |
|--------|------|----------|-------------|
| `createDocument` | POST | `/documents` | Create document from template |
| `createDocumentFromPdf` | POST | `/documents` | Create from uploaded PDF |
| `sendDocument` | POST | `/documents/{id}/send` | Send for signing |
| `getDocumentStatus` | GET | `/documents/{id}` | Get current status |
| `getDocumentDetails` | GET | `/documents/{id}/details` | Get full details |
| `listDocuments` | GET | `/documents` | List with filters |
| `downloadDocument` | GET | `/documents/{id}/download` | Download completed doc |
| `deleteDocument` | DELETE | `/documents/{id}` | Delete document |
| `createSigningSession` | POST | `/documents/{id}/session` | Embedded signing |
| `listTemplates` | GET | `/templates` | List templates |
| `getTemplateDetails` | GET | `/templates/{id}/details` | Template fields/roles |
| `createWebhookSubscription` | POST | `/webhook-subscriptions` | Subscribe to events |
| `deleteWebhookSubscription` | DELETE | `/webhook-subscriptions/{id}` | Unsubscribe |

Each method should:
- Accept typed parameters
- Return typed responses
- Include proper error handling with meaningful error messages
- Log requests at debug level for troubleshooting
- Handle rate limiting with automatic retry

### Step 5: Add Route Stubs

Generate framework-appropriate routes:

**Express Routes** (`src/routes/pandadoc.ts`):
```typescript
import { Router } from 'express';
import { PandaDocService } from '../services/pandadoc';
import { verifyWebhookSignature } from '../middleware/pandadoc-webhook';

const router = Router();
const pandadoc = new PandaDocService();

router.post('/documents', async (req, res) => { /* create */ });
router.get('/documents/:id', async (req, res) => { /* get details */ });
router.post('/documents/:id/send', async (req, res) => { /* send */ });
router.post('/documents/:id/session', async (req, res) => { /* signing session */ });
router.get('/templates', async (req, res) => { /* list templates */ });
router.post('/webhooks', verifyWebhookSignature, async (req, res) => { /* webhook */ });

export default router;
```

**Next.js API Routes** (`app/api/pandadoc/[...path]/route.ts`):
- Use the App Router catch-all pattern
- Generate separate route files if the project prefers granular routes

**FastAPI Routes** (`routers/pandadoc.py`):
```python
from fastapi import APIRouter, Depends, Request
router = APIRouter(prefix="/api/pandadoc", tags=["pandadoc"])
```

**Laravel Routes** (`routes/api.php` additions):
```php
Route::prefix('pandadoc')->group(function () {
    Route::post('/documents', [PandaDocController::class, 'createDocument']);
    // ...
});
```

### Step 6: Webhook Middleware

Generate HMAC-SHA256 signature verification:

```typescript
// Node.js example
import crypto from 'crypto';

export function verifyWebhookSignature(req, res, next) {
  const signature = req.headers['x-pandadoc-signature'];
  const secret = process.env.PANDADOC_WEBHOOK_SECRET;

  if (!signature || !secret) {
    return res.status(401).json({ error: 'Missing signature or secret' });
  }

  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(req.rawBody)
    .digest('hex');

  const valid = crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );

  if (!valid) {
    return res.status(401).json({ error: 'Invalid webhook signature' });
  }

  next();
}
```

### Step 7: Environment Variables

Append to `.env.example` (never modify `.env`):

```env
# PandaDoc API Configuration
PANDADOC_API_KEY=your_api_key_here
PANDADOC_WEBHOOK_SECRET=your_webhook_shared_secret
PANDADOC_ENVIRONMENT=sandbox
# OAuth (optional — only needed for OAuth flow)
# PANDADOC_OAUTH_CLIENT_ID=
# PANDADOC_OAUTH_CLIENT_SECRET=
# PANDADOC_OAUTH_REDIRECT_URI=
```

## File Structure Generated

```
Node.js/TypeScript:
  src/config/pandadoc.ts
  src/services/pandadoc.ts
  src/routes/pandadoc.ts
  src/middleware/pandadoc-webhook.ts
  src/types/pandadoc.ts

Python/FastAPI:
  config/pandadoc.py
  services/pandadoc.py
  routers/pandadoc.py
  middleware/pandadoc_webhook.py

PHP/Laravel:
  config/pandadoc.php
  app/Services/PandaDocService.php
  app/Http/Controllers/PandaDocController.php
  app/Http/Middleware/VerifyPandaDocWebhook.php
  routes/api.php (append)
```

## Tool Access

This skill requires the following tools:
- **Read** — To inspect project files for stack detection
- **Write** — To create new files
- **Edit** — To modify existing files (e.g., adding routes)
- **Bash** — To run install commands and verify file creation
- **Glob** — To find existing files and directories
- **Grep** — To search for existing PandaDoc integration code

## Guardrails

- Never overwrite existing PandaDoc integration files without asking
- Never modify `.env` directly — only update `.env.example`
- Always check for existing PandaDoc config before creating new files
- Follow the project's existing code style (indentation, quotes, semicolons, naming conventions)
- Use the project's existing patterns for imports, error handling, and logging

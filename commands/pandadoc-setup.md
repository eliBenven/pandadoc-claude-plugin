---
description: "Scaffold a full PandaDoc API integration for your project stack (Node/Express, Next.js, Python/FastAPI/Django, PHP/Laravel)"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# /pandadoc-setup [node|python|php]

Scaffold a complete PandaDoc API integration tailored to your project's stack.

## Behavior

1. **Stack Detection**: If no argument is provided, detect the project stack by inspecting:
   - `package.json` for Node.js (check for `express`, `next`, `fastify`, `koa`)
   - `requirements.txt` / `pyproject.toml` / `Pipfile` for Python (check for `fastapi`, `django`, `flask`)
   - `composer.json` for PHP (check for `laravel/framework`, `slim/slim`)
   - If detection fails, ask the user to specify: `node`, `python`, or `php`

2. **Install SDK**: Install the official PandaDoc SDK for the detected stack:
   - **Node.js**: `npm install pandadoc-node-client` (or `yarn add` / `pnpm add` based on lockfile)
   - **Python**: `pip install pandadoc-python-client` (or add to requirements.txt / pyproject.toml)
   - **PHP**: `composer require pandadoc/pandadoc-api` (community package)

3. **Create Config Module**: Generate a configuration module that reads from environment variables:
   - `PANDADOC_API_KEY` — API key (primary auth method)
   - `PANDADOC_OAUTH_CLIENT_ID` — OAuth client ID (optional, for OAuth flow)
   - `PANDADOC_OAUTH_CLIENT_SECRET` — OAuth client secret (optional)
   - `PANDADOC_OAUTH_REDIRECT_URI` — OAuth redirect URI (optional)
   - `PANDADOC_WEBHOOK_SECRET` — Shared secret for webhook signature verification
   - `PANDADOC_ENVIRONMENT` — `sandbox` or `production` (defaults to `sandbox`)
   - Base URL: `https://api.pandadoc.com/public/v1`

4. **Generate Service Layer**: Create a service module/class with typed methods:
   - `createDocument(templateId, recipients, tokens, fields)` — Create document from template
   - `createDocumentFromPdf(file, recipients)` — Create document from uploaded PDF
   - `sendDocument(documentId, message?, subject?)` — Send document for signing
   - `getDocumentStatus(documentId)` — Get current document status
   - `getDocumentDetails(documentId)` — Get full document details
   - `listDocuments(filters?)` — List documents with optional filtering
   - `downloadDocument(documentId, format?)` — Download completed document
   - `deleteDocument(documentId)` — Delete a document
   - `createSigningSession(documentId, recipientId, redirectUrl?)` — Create embedded signing session
   - `listTemplates(filters?)` — List available templates
   - `getTemplateDetails(templateId)` — Get template fields and roles
   - `createWebhookSubscription(url, events)` — Subscribe to webhook events
   - `deleteWebhookSubscription(subscriptionId)` — Remove webhook subscription

5. **Add Route Stubs**: Generate route handlers appropriate to the framework:
   - `POST /api/pandadoc/documents` — Create a new document
   - `GET /api/pandadoc/documents/:id` — Get document details
   - `POST /api/pandadoc/documents/:id/send` — Send document
   - `POST /api/pandadoc/documents/:id/session` — Create signing session
   - `GET /api/pandadoc/templates` — List templates
   - `POST /api/pandadoc/webhooks` — Receive webhook events

6. **Webhook Middleware**: Generate middleware for webhook signature verification using HMAC-SHA256.

7. **Environment File**: Append PandaDoc entries to `.env.example` (never modify `.env` directly).

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `node`   | No       | Force Node.js/TypeScript scaffolding |
| `python` | No       | Force Python scaffolding |
| `php`    | No       | Force PHP/Laravel scaffolding |

## Examples

```
/pandadoc-setup
/pandadoc-setup node
/pandadoc-setup python
/pandadoc-setup php
```

## Output

After scaffolding, display a summary of all created files and next steps:
- List every file created with its path
- Show the environment variables that need to be set
- Provide a link to PandaDoc API docs: https://developers.pandadoc.com
- Remind the user to set their API key before testing

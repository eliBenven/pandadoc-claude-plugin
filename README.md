# PandaDoc Plugin for Claude Code

A comprehensive Claude Code plugin for PandaDoc API integration. Scaffold integrations, generate document creation code, set up webhook handlers, manage templates, and debug API issues -- all from within Claude Code.

## Installation

Clone or copy this plugin into your Claude Code plugins directory:

```bash
# Option 1: Clone directly
git clone https://github.com/eliBenven/pandadoc-claude-plugin.git ~/.claude/plugins/pandadoc

# Option 2: Copy into an existing project
cp -r pandadoc-claude-plugin/.claude-plugin /your-project/
cp -r pandadoc-claude-plugin/commands /your-project/.claude-plugin/
cp -r pandadoc-claude-plugin/skills /your-project/.claude-plugin/
cp -r pandadoc-claude-plugin/agents /your-project/.claude-plugin/
```

Verify installation by running any of the slash commands listed below.

## Available Commands

| Command | Description |
|---------|-------------|
| `/pandadoc-setup [node\|python\|php]` | Scaffold a full PandaDoc integration for your project stack. Detects framework automatically or accepts an explicit argument. Installs SDK, creates config, service layer, routes, and webhook middleware. |
| `/pandadoc-template [uuid]` | Generate code for creating a document from a PandaDoc template. Includes recipient setup, token population, field mapping, and the full draft-to-completion lifecycle. |
| `/pandadoc-webhook [event]` | Set up webhook handler endpoints with HMAC-SHA256 signature verification. Covers all 11 PandaDoc event types. Supports Express, Next.js, FastAPI, and Laravel. |
| `/pandadoc-status` | Generate document status tracking patterns: polling, webhook-based, and hybrid. Includes a status state machine, retry logic with exponential backoff, and UI status badge components. |
| `/pandadoc-errors [code]` | Error code reference and diagnostic tool. Provide a specific HTTP error code (400-503) for detailed diagnostics, or omit for the full reference table with common solutions. |

## Available Skills

| Skill | Description |
|-------|-------------|
| **pandadoc-scaffold-integration** | Full project scaffolding. Detects your stack (Node/Express, Next.js, Python/FastAPI/Django, PHP/Laravel), installs the SDK, and generates config, service layer, routes, webhook middleware, and env templates. |
| **pandadoc-document-creation** | Template-based document creation. Generates code for the full document lifecycle: create from template, populate tokens and fields, send for signing, poll or webhook for completion, and batch creation. |
| **pandadoc-embedded-signing** | Embedded signing sessions. Generates backend session creation, frontend iframe integration with postMessage handling, redirect-based signing flow, session expiry management, and mobile-responsive UI. |
| **pandadoc-webhook-handlers** | Webhook endpoint setup. Covers all 11 event types, HMAC-SHA256 signature verification, framework-specific handlers, idempotency for retries, and dead letter queue for failed processing. |
| **pandadoc-template-management** | Template listing and field discovery. Generates code for listing templates with pagination, getting template details, discovering fields and roles, building field mapping helpers, and caching templates locally. |
| **pandadoc-debug** | API troubleshooting toolkit. Error code reference, diagnostic procedures for each error type, OAuth token refresh, API key rotation, rate limit handling, request/response logging, and a common gotchas checklist. |

## Available Agents

| Agent | Model | Description |
|-------|-------|-------------|
| **pandadoc-codegen** | Sonnet | Generates PandaDoc integration code tailored to your project's stack and conventions. Reads existing codebase patterns and produces consistent, production-ready code. |
| **pandadoc-troubleshooter** | Sonnet | Diagnoses PandaDoc API issues by analyzing error responses, checking configuration, validating webhook signatures, and suggesting fixes with specific code changes. |

## Configuration

Set the following environment variables in your project:

| Variable | Required | Description |
|----------|----------|-------------|
| `PANDADOC_API_KEY` | Yes | Your PandaDoc API key (from Settings > API in the PandaDoc dashboard) |
| `PANDADOC_WEBHOOK_SECRET` | For webhooks | Shared secret for webhook signature verification |
| `PANDADOC_ENVIRONMENT` | No | `sandbox` or `production` (defaults to `sandbox`) |
| `PANDADOC_OAUTH_CLIENT_ID` | For OAuth | OAuth 2.0 client ID (only needed for OAuth flow) |
| `PANDADOC_OAUTH_CLIENT_SECRET` | For OAuth | OAuth 2.0 client secret |
| `PANDADOC_OAUTH_REDIRECT_URI` | For OAuth | OAuth 2.0 redirect URI |

Add these to your `.env` file (never commit this file):

```env
PANDADOC_API_KEY=your_api_key_here
PANDADOC_WEBHOOK_SECRET=your_webhook_shared_secret
PANDADOC_ENVIRONMENT=sandbox
```

### Getting an API Key

1. Log in to [PandaDoc](https://app.pandadoc.com)
2. Navigate to **Settings > API**
3. Click **Generate API Key**
4. Choose **Sandbox** for development or **Production** for live use
5. Copy the key and set it as `PANDADOC_API_KEY`

### PandaDoc API Reference

- API Documentation: https://developers.pandadoc.com
- Base URL: `https://api.pandadoc.com/public/v1`
- Status Page: https://status.pandadoc.com

## Supported Frameworks

This plugin generates code for the following stacks:

- **Node.js**: Express, Next.js (App Router and Pages Router), Fastify, NestJS
- **Python**: FastAPI, Django, Flask
- **PHP**: Laravel

The plugin auto-detects your framework from project configuration files. You can also specify the stack explicitly when running commands.

## Contributing

Contributions are welcome. To contribute:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes
4. Test with Claude Code to verify commands, skills, and agents work correctly
5. Submit a pull request

### Development Guidelines

- Follow the existing file structure and naming conventions
- All command files must include YAML frontmatter with `description` and `allowed-tools`
- All skill files must follow the SKILL.md format with clear instructions and examples
- All agent files must include YAML frontmatter with `model` and `description`
- Keep code examples production-quality and immediately functional
- Cover error handling in all generated code
- Test against the PandaDoc sandbox API before submitting

## License

MIT License. See [LICENSE](LICENSE) for details.

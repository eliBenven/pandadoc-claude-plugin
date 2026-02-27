# Skill: PandaDoc API Debugging

## Description

Diagnose and resolve PandaDoc API issues. Covers error code reference, OAuth token management, API key rotation, rate limit handling, request/response logging, environment debugging, and common integration gotchas.

## When to Use

- User encounters a PandaDoc API error
- User asks to "debug PandaDoc", "fix PandaDoc error", or "troubleshoot API"
- User runs `/pandadoc-errors`
- User needs help understanding error responses or unexpected behavior
- User wants to set up logging for PandaDoc API calls

## Instructions

### Step 1: Error Code Reference Table

| Code | Name | Retryable | Description |
|------|------|-----------|-------------|
| 400 | Bad Request | No | Malformed request payload, invalid fields, or missing required data |
| 401 | Unauthorized | No* | Invalid or expired API key / OAuth token (*retryable after token refresh) |
| 403 | Forbidden | No | Insufficient permissions, wrong workspace, or plan limitation |
| 404 | Not Found | No | Resource doesn't exist, was deleted, or wrong environment |
| 409 | Conflict | No | Operation invalid for current document state |
| 429 | Too Many Requests | Yes | Rate limit exceeded — check Retry-After header |
| 500 | Internal Server Error | Yes | PandaDoc server error — retry with backoff |
| 502 | Bad Gateway | Yes | Infrastructure issue — retry after short delay |
| 503 | Service Unavailable | Yes | Maintenance or overload — check status page and retry |

### Step 2: Diagnostic Steps by Error Type

#### 400 Bad Request — Diagnostic Procedure

1. **Validate JSON syntax**: Run the request body through a JSON validator
2. **Check required fields**: Ensure all required fields are present:
   - For document creation: `name`, `template_uuid` or file upload, `recipients` (with `email`, `first_name`, `last_name`, `role`)
   - For sending: document must exist and be in `draft` status
   - For signing session: document must be in `sent` status, `recipient` email must match
3. **Verify template fields**: Compare your field names character-by-character against the template. Field names are **case-sensitive**.
4. **Check token names**: Tokens must match the template's merge tokens exactly, including casing and punctuation (e.g., `Client.Name` not `client_name`)
5. **Validate email formats**: All recipient emails must be valid RFC 5322 format
6. **Check signing order**: If using sequential signing, `signing_order` must be positive integers
7. **Examine the error response body**: PandaDoc often includes field-level error details

```typescript
// Diagnostic helper: validate request before sending
async function diagnose400Error(error: any, payload: any): Promise<string[]> {
  const issues: string[] = [];

  // Check basic structure
  if (!payload.name) issues.push('Missing required field: name');
  if (!payload.template_uuid && !payload.file) {
    issues.push('Missing required: template_uuid or file upload');
  }
  if (!payload.recipients || payload.recipients.length === 0) {
    issues.push('Missing required: at least one recipient');
  }

  // Validate recipients
  for (const [i, recipient] of (payload.recipients || []).entries()) {
    if (!recipient.email) issues.push(`Recipient[${i}]: missing email`);
    if (!recipient.first_name) issues.push(`Recipient[${i}]: missing first_name`);
    if (!recipient.last_name) issues.push(`Recipient[${i}]: missing last_name`);
    if (!recipient.role) issues.push(`Recipient[${i}]: missing role`);
    if (recipient.email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(recipient.email)) {
      issues.push(`Recipient[${i}]: invalid email format "${recipient.email}"`);
    }
  }

  // If template_uuid is provided, validate fields against template
  if (payload.template_uuid) {
    try {
      const template = await getTemplateDetails(payload.template_uuid);
      const templateFieldNames = new Set(template.fields.map(f => f.name));
      const templateTokenNames = new Set(template.tokens.map(t => t.name));
      const templateRoleNames = new Set(template.roles.map(r => r.name));

      // Check roles
      for (const recipient of payload.recipients || []) {
        if (!templateRoleNames.has(recipient.role)) {
          issues.push(`Recipient role "${recipient.role}" does not exist in template. Available: ${[...templateRoleNames].join(', ')}`);
        }
      }

      // Check tokens
      for (const token of payload.tokens || []) {
        if (!templateTokenNames.has(token.name)) {
          issues.push(`Token "${token.name}" not found in template. Available: ${[...templateTokenNames].join(', ')}`);
        }
      }

      // Check fields
      for (const fieldName of Object.keys(payload.fields || {})) {
        if (!templateFieldNames.has(fieldName)) {
          issues.push(`Field "${fieldName}" not found in template (case-sensitive). Available: ${[...templateFieldNames].join(', ')}`);
        }
      }
    } catch (e) {
      issues.push(`Could not fetch template details: ${e}`);
    }
  }

  return issues;
}
```

#### 401 Unauthorized — Diagnostic Procedure

1. **Check Authorization header format**:
   - API Key: `Authorization: API-Key {your_key}` (note the space after `API-Key`)
   - OAuth: `Authorization: Bearer {access_token}`
2. **Verify no extra whitespace**: Trim the API key, check for trailing newlines
3. **Test with a simple request**: `GET /templates?count=1` — if this fails, the key itself is invalid
4. **Check key environment**: Sandbox keys work only in sandbox mode, production keys only in production
5. **Check OAuth token expiry**: OAuth tokens expire after 1 hour — refresh if needed

```typescript
async function diagnose401Error(): Promise<string[]> {
  const issues: string[] = [];
  const apiKey = process.env.PANDADOC_API_KEY;

  if (!apiKey) {
    issues.push('PANDADOC_API_KEY environment variable is not set');
    return issues;
  }

  if (apiKey !== apiKey.trim()) {
    issues.push('API key contains leading/trailing whitespace');
  }

  if (apiKey.includes('\n') || apiKey.includes('\r')) {
    issues.push('API key contains newline characters');
  }

  // Test the key
  try {
    const response = await fetch('https://api.pandadoc.com/public/v1/templates?count=1', {
      headers: { 'Authorization': `API-Key ${apiKey.trim()}` },
    });

    if (response.status === 401) {
      issues.push('API key is invalid or has been revoked. Generate a new key at https://app.pandadoc.com/a/#/settings/api');
    } else if (response.ok) {
      issues.push('API key is valid — the issue may be with a specific request or resource');
    }
  } catch (e) {
    issues.push(`Network error testing API key: ${e}`);
  }

  return issues;
}
```

#### 429 Rate Limited — Handling

```typescript
async function handleRateLimit<T>(
  fn: () => Promise<T>,
  options: { maxRetries?: number; baseDelay?: number } = {}
): Promise<T> {
  const { maxRetries = 5, baseDelay = 1000 } = options;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error: any) {
      if (error.status !== 429 || attempt === maxRetries) {
        throw error;
      }

      // Parse Retry-After header (seconds)
      const retryAfter = parseInt(error.headers?.['retry-after'] || '0', 10);
      const delay = retryAfter > 0
        ? retryAfter * 1000
        : baseDelay * Math.pow(2, attempt); // Exponential backoff fallback

      // Add jitter (0-1 seconds)
      const jitter = Math.random() * 1000;

      console.warn(
        `Rate limited (429). Retry ${attempt + 1}/${maxRetries} after ${Math.round((delay + jitter) / 1000)}s`
      );

      await new Promise(resolve => setTimeout(resolve, delay + jitter));
    }
  }

  throw new Error('Rate limit: max retries exceeded');
}
```

### Step 3: OAuth Token Refresh Flow

Generate OAuth token management for applications using OAuth instead of API keys.

```typescript
interface OAuthTokens {
  access_token: string;
  refresh_token: string;
  expires_in: number;  // seconds
  token_type: string;
  scope: string;
}

class PandaDocOAuth {
  private accessToken: string = '';
  private refreshToken: string = '';
  private expiresAt: number = 0;

  constructor(
    private clientId: string,
    private clientSecret: string,
    private redirectUri: string
  ) {}

  // Step 1: Generate authorization URL
  getAuthorizationUrl(state: string): string {
    const params = new URLSearchParams({
      client_id: this.clientId,
      redirect_uri: this.redirectUri,
      scope: 'read+write',
      response_type: 'code',
      state,
    });
    return `https://app.pandadoc.com/oauth2/authorize?${params.toString()}`;
  }

  // Step 2: Exchange authorization code for tokens
  async exchangeCode(code: string): Promise<OAuthTokens> {
    const response = await fetch('https://api.pandadoc.com/oauth2/access_token', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({
        grant_type: 'authorization_code',
        client_id: this.clientId,
        client_secret: this.clientSecret,
        code,
        redirect_uri: this.redirectUri,
        scope: 'read+write',
      }),
    });

    if (!response.ok) {
      throw new Error(`OAuth code exchange failed: ${response.status}`);
    }

    const tokens: OAuthTokens = await response.json();
    this.setTokens(tokens);
    return tokens;
  }

  // Step 3: Refresh expired token
  async refreshAccessToken(): Promise<OAuthTokens> {
    if (!this.refreshToken) {
      throw new Error('No refresh token available. User must re-authorize.');
    }

    const response = await fetch('https://api.pandadoc.com/oauth2/access_token', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({
        grant_type: 'refresh_token',
        client_id: this.clientId,
        client_secret: this.clientSecret,
        refresh_token: this.refreshToken,
      }),
    });

    if (!response.ok) {
      throw new Error(`OAuth token refresh failed: ${response.status}`);
    }

    const tokens: OAuthTokens = await response.json();
    this.setTokens(tokens);
    return tokens;
  }

  // Get valid access token (auto-refresh if expired)
  async getAccessToken(): Promise<string> {
    if (Date.now() >= this.expiresAt - 60000) { // Refresh 60s before expiry
      await this.refreshAccessToken();
    }
    return this.accessToken;
  }

  private setTokens(tokens: OAuthTokens): void {
    this.accessToken = tokens.access_token;
    this.refreshToken = tokens.refresh_token;
    this.expiresAt = Date.now() + tokens.expires_in * 1000;
  }
}
```

### Step 4: API Key Rotation Best Practices

Generate guidance and helper code for rotating API keys without downtime:

```typescript
/**
 * API Key Rotation Strategy:
 *
 * 1. Generate a new API key in PandaDoc dashboard (Settings > API)
 * 2. Update the PANDADOC_API_KEY_NEW environment variable with the new key
 * 3. Deploy with dual-key support (accepts both old and new keys)
 * 4. Verify all systems are using the new key
 * 5. Revoke the old key in the PandaDoc dashboard
 * 6. Remove PANDADOC_API_KEY_OLD and rename _NEW to primary
 */

class DualKeyPandaDocClient {
  private primaryKey: string;
  private fallbackKey: string | null;

  constructor() {
    this.primaryKey = process.env.PANDADOC_API_KEY || '';
    this.fallbackKey = process.env.PANDADOC_API_KEY_FALLBACK || null;
  }

  async request(path: string, options: RequestInit = {}): Promise<Response> {
    // Try primary key first
    let response = await this.makeRequest(path, this.primaryKey, options);

    // If 401 and fallback key exists, try fallback
    if (response.status === 401 && this.fallbackKey) {
      console.warn('Primary API key failed, trying fallback key');
      response = await this.makeRequest(path, this.fallbackKey, options);

      if (response.ok) {
        console.warn('Fallback key succeeded — primary key may need rotation');
      }
    }

    return response;
  }

  private async makeRequest(path: string, apiKey: string, options: RequestInit): Promise<Response> {
    return fetch(`https://api.pandadoc.com/public/v1${path}`, {
      ...options,
      headers: {
        'Authorization': `API-Key ${apiKey}`,
        'Content-Type': 'application/json',
        ...options.headers,
      },
    });
  }
}
```

### Step 5: Request/Response Logging

Generate a logging interceptor for PandaDoc API calls:

```typescript
interface ApiLogEntry {
  timestamp: string;
  method: string;
  url: string;
  requestHeaders: Record<string, string>;
  requestBody?: any;
  responseStatus: number;
  responseHeaders: Record<string, string>;
  responseBody?: any;
  duration: number;
  error?: string;
}

class PandaDocLogger {
  private logs: ApiLogEntry[] = [];
  private maxLogs: number;
  private logLevel: 'none' | 'errors' | 'all';

  constructor(options: { maxLogs?: number; logLevel?: 'none' | 'errors' | 'all' } = {}) {
    this.maxLogs = options.maxLogs || 100;
    this.logLevel = options.logLevel || 'errors';
  }

  async loggedFetch(url: string, options: RequestInit = {}): Promise<Response> {
    const start = Date.now();
    const entry: Partial<ApiLogEntry> = {
      timestamp: new Date().toISOString(),
      method: options.method || 'GET',
      url: this.sanitizeUrl(url),
      requestHeaders: this.sanitizeHeaders(options.headers as Record<string, string>),
      requestBody: options.body ? this.sanitizeBody(JSON.parse(options.body as string)) : undefined,
    };

    try {
      const response = await fetch(url, options);
      entry.responseStatus = response.status;
      entry.responseHeaders = Object.fromEntries(response.headers.entries());
      entry.duration = Date.now() - start;

      // Clone response to read body without consuming it
      const clone = response.clone();
      try {
        entry.responseBody = await clone.json();
      } catch {
        entry.responseBody = await clone.text();
      }

      this.addLog(entry as ApiLogEntry);
      return response;
    } catch (error: any) {
      entry.error = error.message;
      entry.duration = Date.now() - start;
      entry.responseStatus = 0;
      entry.responseHeaders = {};
      this.addLog(entry as ApiLogEntry);
      throw error;
    }
  }

  private addLog(entry: ApiLogEntry): void {
    const shouldLog = this.logLevel === 'all' ||
      (this.logLevel === 'errors' && (entry.responseStatus >= 400 || entry.error));

    if (!shouldLog) return;

    this.logs.push(entry);
    if (this.logs.length > this.maxLogs) {
      this.logs.shift(); // Remove oldest log
    }

    // Console output
    const prefix = entry.responseStatus >= 400 ? 'ERROR' : 'INFO';
    console.log(
      `[PandaDoc ${prefix}] ${entry.method} ${entry.url} -> ${entry.responseStatus} (${entry.duration}ms)`
    );

    if (entry.responseStatus >= 400) {
      console.log(`  Response: ${JSON.stringify(entry.responseBody)}`);
    }
  }

  getRecentLogs(count = 10): ApiLogEntry[] {
    return this.logs.slice(-count);
  }

  getErrorLogs(): ApiLogEntry[] {
    return this.logs.filter(l => l.responseStatus >= 400 || l.error);
  }

  // Remove sensitive data from logged headers
  private sanitizeHeaders(headers: Record<string, string> = {}): Record<string, string> {
    const sanitized = { ...headers };
    if (sanitized['Authorization']) {
      sanitized['Authorization'] = sanitized['Authorization'].replace(
        /(?:API-Key |Bearer )(.{4}).*(.{4})$/,
        (_, prefix, suffix) => `API-Key ${prefix}****${suffix}`
      );
    }
    return sanitized;
  }

  // Remove sensitive data from logged bodies
  private sanitizeBody(body: any): any {
    if (!body || typeof body !== 'object') return body;
    const sanitized = { ...body };
    // Redact recipient emails in logs if needed
    if (sanitized.recipients) {
      sanitized.recipients = sanitized.recipients.map((r: any) => ({
        ...r,
        email: r.email ? `${r.email.substring(0, 3)}***@***` : undefined,
      }));
    }
    return sanitized;
  }

  private sanitizeUrl(url: string): string {
    // Remove query parameters that might contain sensitive data
    try {
      const parsed = new URL(url);
      return `${parsed.origin}${parsed.pathname}`;
    } catch {
      return url;
    }
  }
}
```

### Step 6: Sandbox vs Production Debugging

```typescript
/**
 * Environment Debugging Checklist:
 *
 * PandaDoc uses the SAME base URL for both environments.
 * The API key type determines which environment you're working in.
 *
 * Common issues:
 * 1. Using a sandbox API key to access production documents (404)
 * 2. Using a production API key to access sandbox documents (404)
 * 3. Creating documents in sandbox but looking for them in production
 * 4. Webhook subscriptions are environment-specific
 *
 * How to verify your environment:
 */

async function detectPandaDocEnvironment(): Promise<{
  environment: string;
  workspaceName: string;
  keyValid: boolean;
}> {
  const apiKey = process.env.PANDADOC_API_KEY;
  if (!apiKey) {
    return { environment: 'unknown', workspaceName: '', keyValid: false };
  }

  try {
    // A simple template list call to verify the key and detect environment
    const response = await fetch('https://api.pandadoc.com/public/v1/templates?count=1', {
      headers: { 'Authorization': `API-Key ${apiKey}` },
    });

    if (response.status === 401) {
      return { environment: 'unknown', workspaceName: '', keyValid: false };
    }

    // Check response headers for environment hints
    const isSandbox = process.env.PANDADOC_ENVIRONMENT === 'sandbox';

    return {
      environment: isSandbox ? 'sandbox' : 'production',
      workspaceName: 'Detected via API',
      keyValid: response.ok,
    };
  } catch (e) {
    return { environment: 'error', workspaceName: '', keyValid: false };
  }
}
```

### Step 7: Common Gotchas Reference

Generate a diagnostic checklist that covers the most frequent integration mistakes:

```typescript
const PANDADOC_GOTCHAS = [
  {
    id: 'state-for-signing',
    title: 'Document not in correct state for signing',
    description: 'A signing session can only be created for documents in "document.sent" or "document.viewed" status.',
    symptoms: ['409 Conflict when creating signing session', 'Error: "document is not in valid state"'],
    fix: 'Check document status with GET /documents/{id} before creating a session. Ensure the document has been sent first.',
  },
  {
    id: 'recipient-email-mismatch',
    title: 'Recipient email mismatch in signing session',
    description: 'The recipient email in the signing session request must exactly match the email used when the document was created.',
    symptoms: ['400 or 404 when creating signing session', 'Session created but signer sees error'],
    fix: 'Compare the recipient email character by character. Check for case differences, extra spaces, or encoding issues.',
  },
  {
    id: 'field-case-sensitivity',
    title: 'Template field name case sensitivity',
    description: 'PandaDoc field and token names are case-sensitive. "Client.Name" and "client.name" are different.',
    symptoms: ['400 Bad Request', 'Fields not populated in document', 'Tokens showing placeholder text'],
    fix: 'Use GET /templates/{id}/details to get exact field names and use them verbatim in your code.',
  },
  {
    id: 'webhook-body-parsing',
    title: 'Webhook signature fails due to body parsing',
    description: 'HMAC signature is computed on the raw request body. If middleware parses JSON before verification, the raw bytes are lost.',
    symptoms: ['All webhook signature verifications fail', 'Signature mismatch errors'],
    fix: 'Configure raw body capture BEFORE JSON parsing middleware. In Express: use express.raw() on the webhook route.',
  },
  {
    id: 'pdf-content-type',
    title: 'Wrong Content-Type for PDF upload',
    description: 'When uploading PDFs to create documents, use multipart/form-data, not application/json.',
    symptoms: ['400 Bad Request on document creation with file', 'Empty document created'],
    fix: 'Use multipart/form-data with the file in a "file" field and metadata in a "data" field.',
  },
  {
    id: 'polling-rate-limits',
    title: 'Rate limits from aggressive polling',
    description: 'Polling document status too frequently (under 2 seconds) will trigger rate limits (429).',
    symptoms: ['429 Too Many Requests', 'Intermittent API failures'],
    fix: 'Use minimum 2-second intervals for polling. Prefer webhooks for production. Implement exponential backoff.',
  },
  {
    id: 'sandbox-production-mix',
    title: 'Mixing sandbox and production resources',
    description: 'Resources (documents, templates) created in sandbox are not visible with production API keys and vice versa.',
    symptoms: ['404 Not Found for documents you know exist', 'Empty template list'],
    fix: 'Verify which API key type you are using. Check PANDADOC_ENVIRONMENT config. Use the same environment consistently.',
  },
];
```

## Tool Access

This skill requires the following tools:
- **Read** — To inspect existing PandaDoc integration code and configuration
- **Write** — To create diagnostic scripts and logging utilities
- **Edit** — To add error handling and logging to existing code
- **Bash** — To run diagnostic commands and test API connectivity
- **Glob** — To find PandaDoc-related files in the project
- **Grep** — To search for error patterns, API keys, and configuration references

## Guardrails

- Never log or display full API keys — always mask the middle characters
- Never store or transmit API keys in plain text outside of environment variables
- Sanitize recipient PII (emails, names) in debug logs for production environments
- Always check PandaDoc status page (https://status.pandadoc.com) before extensive debugging of 5xx errors
- Recommend webhooks over polling whenever possible to reduce API load
- When diagnosing 401 errors, never ask the user to share their API key — guide them to test it themselves

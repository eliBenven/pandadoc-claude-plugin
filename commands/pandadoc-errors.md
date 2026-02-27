---
description: "PandaDoc API error code reference and diagnostic tool — get causes and fixes for specific error codes or view the full reference"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# /pandadoc-errors [code]

Error code reference and diagnostic tool. If given a specific HTTP error code, explains the cause and provides detailed fix steps. Without a code, displays the full error reference table with common solutions.

## Behavior

### With Error Code Argument

When a specific error code is provided, display detailed diagnostics:

1. **Error Summary**: What this error means in the PandaDoc API context
2. **Common Causes**: Ranked list of most likely causes
3. **Diagnostic Steps**: Step-by-step guide to identify the root cause
4. **Fix Examples**: Code examples showing the correct approach
5. **Related Errors**: Other errors that may be related

### Without Error Code Argument

Display the complete error reference table:

---

## Error Reference

### 400 Bad Request

**Meaning**: The request payload is malformed or contains invalid data.

**Common Causes**:
- Missing required fields (`name`, `template_uuid`, `recipients`)
- Invalid recipient email format
- Template field name mismatch (field names are case-sensitive)
- Invalid field value type (e.g., string where number expected)
- Malformed JSON payload
- Empty recipients array
- Invalid `signing_order` values (must be positive integers)
- Token name doesn't match any token in the template

**Diagnostic Steps**:
1. Validate your JSON payload against the API schema
2. Check that all recipient emails are valid
3. Verify template UUID exists by calling GET /templates/{id}
4. Compare your field names exactly (case-sensitive) against template field names
5. Ensure all required fields for the endpoint are present
6. Check token names match the template's merge tokens exactly

**Fix Pattern**:
```javascript
// Validate payload before sending
function validateDocumentPayload(payload) {
  if (!payload.name) throw new Error('Document name is required');
  if (!payload.template_uuid) throw new Error('Template UUID is required');
  if (!payload.recipients?.length) throw new Error('At least one recipient is required');
  for (const recipient of payload.recipients) {
    if (!recipient.email?.match(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)) {
      throw new Error(`Invalid email: ${recipient.email}`);
    }
    if (!recipient.role) throw new Error('Recipient role is required');
  }
}
```

---

### 401 Unauthorized

**Meaning**: Authentication failed. The API key or OAuth token is invalid or expired.

**Common Causes**:
- Missing `Authorization` header
- Incorrect header format (should be `API-Key {key}` or `Bearer {token}`)
- API key has been revoked or rotated
- OAuth access token has expired (tokens expire after 1 hour)
- Using sandbox key against production or vice versa
- Extra whitespace in the API key string

**Diagnostic Steps**:
1. Verify the Authorization header format: `Authorization: API-Key YOUR_KEY`
2. Test the key with a simple GET /templates request
3. Check if the key is sandbox or production (they look different)
4. If using OAuth, check the token expiry and refresh if needed
5. Verify the key hasn't been rotated in the PandaDoc dashboard

**Fix Pattern**:
```javascript
// Correct Authorization header
const headers = {
  'Authorization': `API-Key ${process.env.PANDADOC_API_KEY}`,
  'Content-Type': 'application/json'
};

// For OAuth — refresh token when expired
async function getValidToken() {
  if (isTokenExpired(accessToken)) {
    const refreshed = await refreshOAuthToken(refreshToken);
    accessToken = refreshed.access_token;
  }
  return accessToken;
}
```

---

### 403 Forbidden

**Meaning**: The authenticated user does not have permission to perform this action.

**Common Causes**:
- API key doesn't have the required scope/permissions
- Attempting to access a document owned by another workspace
- Workspace plan doesn't include the requested feature (e.g., embedded signing)
- Attempting to modify a document in a terminal state (completed, voided)
- IP allowlist restrictions on the API key

**Diagnostic Steps**:
1. Check the API key permissions in PandaDoc dashboard > Settings > API
2. Verify the document belongs to the same workspace as the API key
3. Check your PandaDoc plan supports the feature you're using
4. Verify the document is in a state that allows the requested operation

---

### 404 Not Found

**Meaning**: The requested resource does not exist.

**Common Causes**:
- Invalid document ID or template UUID
- Document was deleted
- Typo in the API endpoint path
- Using sandbox ID in production or vice versa
- Document ID from a different workspace

**Diagnostic Steps**:
1. Verify the document/template ID is correct
2. Confirm the resource hasn't been deleted
3. Check you're using the correct environment (sandbox vs production)
4. List documents/templates to verify the resource exists
5. Verify the URL path matches the API documentation exactly

---

### 409 Conflict

**Meaning**: The request conflicts with the current state of the resource.

**Common Causes**:
- Attempting to send a document that's already been sent
- Attempting to create a signing session for a document not in `sent` status
- Concurrent modification of the same document
- Attempting to void a completed document

**Diagnostic Steps**:
1. Check the current document status with GET /documents/{id}
2. Verify the operation is valid for the document's current state
3. Implement status checks before state-changing operations
4. Add retry logic with status verification for concurrent scenarios

**Fix Pattern**:
```javascript
async function sendDocumentSafely(documentId) {
  const doc = await pandadoc.getDocument(documentId);
  if (doc.status !== 'document.draft') {
    throw new Error(`Cannot send document in status: ${doc.status}`);
  }
  return await pandadoc.sendDocument(documentId);
}
```

---

### 429 Too Many Requests

**Meaning**: Rate limit exceeded. PandaDoc enforces per-minute and per-hour rate limits.

**Common Causes**:
- Too many API calls in a short period
- Aggressive polling interval
- Batch operations without rate limiting
- No caching layer for frequently accessed data (e.g., template listings)

**Rate Limits** (approximate, varies by plan):
- Standard: 120 requests per minute
- Enterprise: Higher limits (check your plan)

**Diagnostic Steps**:
1. Check the `Retry-After` header in the response for wait time
2. Review your polling intervals (should be at least 2 seconds)
3. Implement caching for read-heavy operations
4. Add rate limiting to batch operations

**Fix Pattern**:
```javascript
async function requestWithRateLimit(fn, retries = 3) {
  for (let attempt = 0; attempt < retries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 429) {
        const retryAfter = parseInt(error.headers['retry-after'] || '5', 10);
        const delay = retryAfter * 1000 + Math.random() * 1000;
        console.warn(`Rate limited. Retrying after ${retryAfter}s (attempt ${attempt + 1})`);
        await new Promise(resolve => setTimeout(resolve, delay));
        continue;
      }
      throw error;
    }
  }
  throw new Error('Max retries exceeded for rate-limited request');
}
```

---

### 500 Internal Server Error

**Meaning**: An unexpected error occurred on PandaDoc's servers.

**Common Causes**:
- Temporary PandaDoc service issue
- Malformed request that triggers a server-side error (edge case)
- Large document processing timeout

**Diagnostic Steps**:
1. Retry the request after a brief delay (exponential backoff)
2. Check PandaDoc status page: https://status.pandadoc.com
3. Verify the request payload is well-formed
4. If persistent, contact PandaDoc support with the request ID from the response headers

---

### 502 Bad Gateway

**Meaning**: PandaDoc's infrastructure received an invalid response from an upstream server.

**Diagnostic Steps**:
1. Retry after 5-10 seconds
2. Check https://status.pandadoc.com for ongoing incidents
3. If persistent across multiple retries, contact PandaDoc support

---

### 503 Service Unavailable

**Meaning**: PandaDoc service is temporarily unavailable, likely due to maintenance or high load.

**Diagnostic Steps**:
1. Check the `Retry-After` header
2. Retry with exponential backoff
3. Check https://status.pandadoc.com
4. Queue the operation for later retry if non-urgent

---

## Common Gotchas

1. **Document not in correct state for signing**: You must send a document before creating a signing session. The document must be in `document.sent` status.

2. **Recipient email mismatch**: When creating a signing session, the recipient email must exactly match the email used when creating the document.

3. **Template field name case sensitivity**: Field names like `Client.Name` and `client.name` are different fields. Always match the exact casing from the template.

4. **Sandbox vs Production keys**: Sandbox and production use the same API URL. The key type determines the environment. Sandbox keys typically start with a different prefix.

5. **Webhook signature timing**: Webhook signatures are computed on the raw request body. If your framework parses the body before you verify the signature, you'll get verification failures.

6. **PDF upload Content-Type**: When uploading PDFs, use `multipart/form-data`, not `application/json`.

7. **Rate limits on polling**: Status polling counts against your rate limit. Use reasonable intervals (minimum 2 seconds) and prefer webhooks for production.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `code`   | No       | HTTP error code (400, 401, 403, 404, 409, 429, 500, 502, 503) |

## Examples

```
/pandadoc-errors
/pandadoc-errors 401
/pandadoc-errors 429
```

## Output

- If a code is provided: Display the detailed diagnostics for that specific error
- If no code is provided: Display the full reference table above
- In both cases, include the "Common Gotchas" section as it applies to many error scenarios

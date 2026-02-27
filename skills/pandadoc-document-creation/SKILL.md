# Skill: PandaDoc Document Creation

## Description

Generate production-ready code for creating PandaDoc documents from templates. Handles recipient setup, token population, field mapping, the full document lifecycle (draft to completion), batch creation, and comprehensive error handling.

## When to Use

- User wants to create documents from PandaDoc templates
- User asks to "generate a contract", "create a document", or "send for signing"
- User runs `/pandadoc-template`
- User needs to map application data to PandaDoc template fields

## Instructions

### Step 1: Template Identification

If a template UUID is provided, use it directly. Otherwise, help the user discover templates:

```typescript
// List available templates
const templates = await pandadoc.listTemplates({
  q: 'search term',        // Optional search query
  tag: 'contracts',         // Optional tag filter
  folder_uuid: 'folder-id', // Optional folder filter
  count: 50,                // Items per page (max 100)
  page: 1                   // Page number
});
```

**API Call:**
```
GET https://api.pandadoc.com/public/v1/templates?count=50&page=1
Authorization: API-Key {key}
```

### Step 2: Template Field Discovery

Before generating document creation code, discover the template's fields and roles:

```
GET https://api.pandadoc.com/public/v1/templates/{template_uuid}/details
Authorization: API-Key {key}
```

Response includes:
- `roles` — Required recipient roles with their properties
- `fields` — All fillable fields with names, types, and default values
- `tokens` — Merge tokens that can be populated at creation time

Use this information to generate accurate field mappings.

### Step 3: Generate Document Creation Code

**Core document creation function:**

```typescript
interface CreateDocumentParams {
  templateUuid: string;
  name: string;
  recipients: Recipient[];
  tokens?: Token[];
  fields?: Record<string, FieldValue>;
  metadata?: Record<string, string>;
  tags?: string[];
  pricingTables?: PricingTable[];
}

interface Recipient {
  email: string;
  first_name: string;
  last_name: string;
  role: string;
  signing_order?: number;
}

interface Token {
  name: string;
  value: string;
}

interface FieldValue {
  value: string | number | boolean;
}

async function createDocument(params: CreateDocumentParams): Promise<DocumentResponse> {
  const payload = {
    name: params.name,
    template_uuid: params.templateUuid,
    recipients: params.recipients,
    tokens: params.tokens || [],
    fields: params.fields || {},
    metadata: params.metadata || {},
    tags: params.tags || [],
    pricing_tables: params.pricingTables,
  };

  const response = await fetch('https://api.pandadoc.com/public/v1/documents', {
    method: 'POST',
    headers: {
      'Authorization': `API-Key ${apiKey}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(payload),
  });

  if (!response.ok) {
    const error = await response.json();
    throw new PandaDocError(response.status, error);
  }

  return response.json();
}
```

**API Call:**
```
POST https://api.pandadoc.com/public/v1/documents
Authorization: API-Key {key}
Content-Type: application/json

{
  "name": "Sales Agreement - Acme Corp",
  "template_uuid": "tpl_abc123",
  "recipients": [
    {
      "email": "jane@acme.com",
      "first_name": "Jane",
      "last_name": "Doe",
      "role": "Client",
      "signing_order": 1
    }
  ],
  "tokens": [
    { "name": "Client.Company", "value": "Acme Corp" },
    { "name": "Contract.StartDate", "value": "2026-03-01" },
    { "name": "Contract.Value", "value": "$50,000" }
  ],
  "fields": {
    "payment_terms": { "value": "Net 30" },
    "auto_renew": { "value": true }
  },
  "metadata": {
    "salesforce_id": "OPP-12345",
    "internal_ref": "SA-2026-001"
  },
  "tags": ["sales", "auto-generated", "q1-2026"]
}
```

### Step 4: Token Population Helpers

Generate a mapping utility that transforms application data into PandaDoc tokens:

```typescript
interface TokenMapping {
  tokenName: string;
  sourceField: string;
  transform?: (value: any) => string;
}

const tokenMappings: TokenMapping[] = [
  { tokenName: 'Client.Name', sourceField: 'companyName' },
  { tokenName: 'Client.Address', sourceField: 'address', transform: formatAddress },
  { tokenName: 'Contract.Date', sourceField: 'startDate', transform: formatDate },
  { tokenName: 'Contract.Value', sourceField: 'totalValue', transform: formatCurrency },
];

function mapDataToTokens(data: Record<string, any>, mappings: TokenMapping[]): Token[] {
  return mappings
    .filter(m => data[m.sourceField] != null)
    .map(m => ({
      name: m.tokenName,
      value: m.transform ? m.transform(data[m.sourceField]) : String(data[m.sourceField]),
    }));
}
```

Include standard transform functions:
- `formatDate(date)` — Format to locale-appropriate string
- `formatCurrency(amount, currency?)` — Format with currency symbol
- `formatAddress(address)` — Combine address components
- `formatPhone(phone)` — Normalize phone number format
- `formatPercentage(value)` — Format as percentage string

### Step 5: Field Mapping

Generate field mapping with type validation:

```typescript
interface FieldMapping {
  pandadocFieldName: string;
  sourceField: string;
  type: 'text' | 'checkbox' | 'date' | 'dropdown' | 'initials' | 'number';
  required: boolean;
  transform?: (value: any) => string | number | boolean;
}

function mapDataToFields(
  data: Record<string, any>,
  mappings: FieldMapping[]
): Record<string, FieldValue> {
  const fields: Record<string, FieldValue> = {};
  const errors: string[] = [];

  for (const mapping of mappings) {
    const value = data[mapping.sourceField];

    if (value == null && mapping.required) {
      errors.push(`Required field "${mapping.pandadocFieldName}" is missing (source: ${mapping.sourceField})`);
      continue;
    }

    if (value == null) continue;

    const transformedValue = mapping.transform ? mapping.transform(value) : value;
    fields[mapping.pandadocFieldName] = { value: transformedValue };
  }

  if (errors.length > 0) {
    throw new FieldMappingError(errors);
  }

  return fields;
}
```

### Step 6: Document Lifecycle Management

Generate the full lifecycle flow:

```typescript
async function createAndSendDocument(params: CreateDocumentParams): Promise<string> {
  // Step 1: Create document (status: document.uploaded -> document.draft)
  const doc = await createDocument(params);
  const documentId = doc.id;

  // Step 2: Wait for document to be in draft status
  // (processing from uploaded to draft can take a few seconds)
  await waitForStatus(documentId, 'document.draft', { maxWait: 30000 });

  // Step 3: Send document (status: document.draft -> document.sent)
  await sendDocument(documentId, {
    message: 'Please review and sign this document.',
    subject: `${params.name} - Ready for Signature`,
    silent: false, // Set true to skip email notification
  });

  return documentId;
}

async function sendDocument(
  documentId: string,
  options?: { message?: string; subject?: string; silent?: boolean }
): Promise<void> {
  await fetch(`https://api.pandadoc.com/public/v1/documents/${documentId}/send`, {
    method: 'POST',
    headers: {
      'Authorization': `API-Key ${apiKey}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      message: options?.message || 'Please review and sign.',
      subject: options?.subject,
      silent: options?.silent || false,
    }),
  });
}

async function waitForStatus(
  documentId: string,
  targetStatus: string,
  options: { maxWait?: number; interval?: number } = {}
): Promise<void> {
  const { maxWait = 30000, interval = 2000 } = options;
  const start = Date.now();

  while (Date.now() - start < maxWait) {
    const doc = await getDocumentStatus(documentId);
    if (doc.status === targetStatus) return;
    if (['document.error', 'document.voided', 'document.declined'].includes(doc.status)) {
      throw new Error(`Document reached terminal status: ${doc.status}`);
    }
    await delay(interval);
  }

  throw new Error(`Timeout waiting for document ${documentId} to reach status ${targetStatus}`);
}
```

### Step 7: Batch Document Creation

Generate a batch utility with rate limit awareness:

```typescript
interface BatchResult {
  success: { index: number; documentId: string }[];
  failed: { index: number; error: Error }[];
}

async function createDocumentsBatch(
  documents: CreateDocumentParams[],
  options: { delayMs?: number; sendAfterCreate?: boolean } = {}
): Promise<BatchResult> {
  const { delayMs = 1000, sendAfterCreate = false } = options;
  const result: BatchResult = { success: [], failed: [] };

  for (let i = 0; i < documents.length; i++) {
    try {
      const doc = await createDocument(documents[i]);
      result.success.push({ index: i, documentId: doc.id });

      if (sendAfterCreate) {
        await waitForStatus(doc.id, 'document.draft');
        await sendDocument(doc.id);
      }
    } catch (error) {
      result.failed.push({ index: i, error: error as Error });
    }

    // Rate limit: wait between requests
    if (i < documents.length - 1) {
      await delay(delayMs);
    }
  }

  return result;
}
```

### Step 8: Error Handling

Generate comprehensive error handling:

```typescript
class PandaDocError extends Error {
  constructor(
    public statusCode: number,
    public apiError: any,
    message?: string
  ) {
    super(message || `PandaDoc API error ${statusCode}: ${JSON.stringify(apiError)}`);
    this.name = 'PandaDocError';
  }

  get isRateLimited(): boolean { return this.statusCode === 429; }
  get isAuthError(): boolean { return this.statusCode === 401; }
  get isNotFound(): boolean { return this.statusCode === 404; }
  get isConflict(): boolean { return this.statusCode === 409; }
  get isServerError(): boolean { return this.statusCode >= 500; }
  get isRetryable(): boolean { return this.isRateLimited || this.isServerError; }
}

class FieldMappingError extends Error {
  constructor(public mismatches: string[]) {
    super(`Field mapping errors:\n${mismatches.join('\n')}`);
    this.name = 'FieldMappingError';
  }
}
```

## Tool Access

This skill requires the following tools:
- **Read** — To inspect existing code patterns and template configurations
- **Write** — To create document creation modules
- **Edit** — To integrate with existing service layers
- **Bash** — To run tests and verify code
- **Glob** — To find related files in the project
- **Grep** — To search for existing PandaDoc usage patterns

## Guardrails

- Always discover template fields before generating field mappings to avoid mismatches
- Field names are case-sensitive — warn the user about this
- Never hardcode API keys — always use environment variables
- Include rate limit handling in all API calls
- Validate required fields before making API calls to provide better error messages
- Follow the project's existing error handling patterns
- Include TypeScript types / Python type hints / PHP docblocks appropriate to the project

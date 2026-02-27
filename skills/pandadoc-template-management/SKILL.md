# Skill: PandaDoc Template Management

## Description

Generate code for listing, inspecting, and working with PandaDoc templates. Covers template listing with pagination and filtering, field discovery, template-to-document field mapping helpers, and local template registry/caching for performance.

## When to Use

- User needs to list available PandaDoc templates
- User wants to discover what fields, roles, and tokens a template contains
- User needs to map application data to PandaDoc template fields
- User asks about "templates", "template fields", or "template discovery"
- User wants to cache template data to avoid repeated API calls

## Instructions

### Step 1: List Templates

Generate code for fetching templates with pagination and filtering.

**API Call:**
```
GET https://api.pandadoc.com/public/v1/templates
Authorization: API-Key {key}

Query Parameters:
  q          - Search by template name (string)
  tag        - Filter by tag (string, can repeat for multiple tags)
  folder_uuid - Filter by folder UUID (string)
  count      - Items per page, max 100 (number, default 50)
  page       - Page number, 1-based (number, default 1)
  deleted    - Include deleted templates (boolean, default false)
```

**Response:**
```json
{
  "results": [
    {
      "id": "tpl_abc123def456",
      "name": "Sales Agreement",
      "date_created": "2026-01-10T09:00:00.000Z",
      "date_modified": "2026-01-12T14:30:00.000Z",
      "version": "3",
      "tags": ["sales", "agreements"],
      "folder": {
        "uuid": "folder-uuid",
        "name": "Sales Templates"
      }
    }
  ],
  "count": 1,
  "page": 1,
  "total": 25
}
```

**TypeScript Implementation:**

```typescript
interface ListTemplatesOptions {
  query?: string;
  tags?: string[];
  folderUuid?: string;
  page?: number;
  count?: number;
  deleted?: boolean;
}

interface TemplateListItem {
  id: string;
  name: string;
  date_created: string;
  date_modified: string;
  version: string;
  tags: string[];
  folder?: { uuid: string; name: string };
}

interface TemplateListResponse {
  results: TemplateListItem[];
  count: number;
  page: number;
  total: number;
}

async function listTemplates(options: ListTemplatesOptions = {}): Promise<TemplateListResponse> {
  const params = new URLSearchParams();

  if (options.query) params.set('q', options.query);
  if (options.folderUuid) params.set('folder_uuid', options.folderUuid);
  if (options.page) params.set('page', String(options.page));
  if (options.count) params.set('count', String(Math.min(options.count, 100)));
  if (options.deleted) params.set('deleted', 'true');
  if (options.tags) {
    for (const tag of options.tags) {
      params.append('tag', tag);
    }
  }

  const response = await fetch(
    `https://api.pandadoc.com/public/v1/templates?${params.toString()}`,
    {
      headers: { 'Authorization': `API-Key ${apiKey}` },
    }
  );

  if (!response.ok) {
    throw new PandaDocError(response.status, await response.json());
  }

  return response.json();
}

// Fetch ALL templates across pages
async function listAllTemplates(options: Omit<ListTemplatesOptions, 'page'> = {}): Promise<TemplateListItem[]> {
  const allTemplates: TemplateListItem[] = [];
  let page = 1;
  const count = options.count || 100;

  while (true) {
    const response = await listTemplates({ ...options, page, count });
    allTemplates.push(...response.results);

    if (allTemplates.length >= response.total || response.results.length < count) {
      break;
    }

    page++;
    // Respect rate limits
    await delay(500);
  }

  return allTemplates;
}
```

**Python Implementation:**

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class ListTemplatesOptions:
    query: Optional[str] = None
    tags: Optional[list[str]] = None
    folder_uuid: Optional[str] = None
    page: int = 1
    count: int = 50
    deleted: bool = False

async def list_templates(options: ListTemplatesOptions = ListTemplatesOptions()) -> dict:
    params = {}
    if options.query:
        params["q"] = options.query
    if options.folder_uuid:
        params["folder_uuid"] = options.folder_uuid
    if options.page:
        params["page"] = options.page
    if options.count:
        params["count"] = min(options.count, 100)
    if options.deleted:
        params["deleted"] = "true"
    if options.tags:
        params["tag"] = options.tags  # httpx/requests handle list params

    response = await client.get(
        "https://api.pandadoc.com/public/v1/templates",
        params=params,
        headers={"Authorization": f"API-Key {api_key}"},
    )
    response.raise_for_status()
    return response.json()
```

### Step 2: Get Template Details

Fetch complete template information including fields, roles, and tokens.

**API Call:**
```
GET https://api.pandadoc.com/public/v1/templates/{template_id}/details
Authorization: API-Key {key}
```

**Response:**
```json
{
  "id": "tpl_abc123def456",
  "name": "Sales Agreement",
  "date_created": "2026-01-10T09:00:00.000Z",
  "date_modified": "2026-01-12T14:30:00.000Z",
  "version": "3",
  "roles": [
    {
      "id": "role-uuid",
      "name": "Client",
      "signing_order": 1,
      "preassigned_person": null
    },
    {
      "id": "role-uuid-2",
      "name": "Company Representative",
      "signing_order": 2,
      "preassigned_person": {
        "email": "rep@company.com",
        "first_name": "John",
        "last_name": "Smith"
      }
    }
  ],
  "fields": [
    {
      "uuid": "field-uuid-1",
      "name": "payment_terms",
      "title": "Payment Terms",
      "type": "text",
      "placeholder": "e.g., Net 30",
      "assigned_to": { "role": "Client" }
    },
    {
      "uuid": "field-uuid-2",
      "name": "auto_renew",
      "title": "Auto-Renew",
      "type": "checkbox",
      "assigned_to": { "role": "Client" }
    },
    {
      "uuid": "field-uuid-3",
      "name": "start_date",
      "title": "Start Date",
      "type": "date",
      "assigned_to": { "role": "Client" }
    }
  ],
  "tokens": [
    { "name": "Client.Name", "value": "" },
    { "name": "Client.Company", "value": "" },
    { "name": "Client.Address", "value": "" },
    { "name": "Contract.Date", "value": "" },
    { "name": "Contract.Value", "value": "" }
  ],
  "tags": ["sales", "agreements"],
  "content_placeholders": [
    {
      "uuid": "placeholder-uuid",
      "name": "additional_terms",
      "block_id": "block-uuid"
    }
  ],
  "pricing": {
    "tables": [
      {
        "name": "Pricing Table 1",
        "data_merge": true,
        "columns": ["Name", "Description", "Qty", "Price", "Total"]
      }
    ]
  }
}
```

**TypeScript Implementation:**

```typescript
interface TemplateRole {
  id: string;
  name: string;
  signing_order: number;
  preassigned_person: {
    email: string;
    first_name: string;
    last_name: string;
  } | null;
}

interface TemplateField {
  uuid: string;
  name: string;
  title: string;
  type: 'text' | 'checkbox' | 'date' | 'dropdown' | 'initials' | 'signature' | 'number';
  placeholder?: string;
  assigned_to: { role: string };
}

interface TemplateToken {
  name: string;
  value: string;
}

interface TemplateDetails {
  id: string;
  name: string;
  date_created: string;
  date_modified: string;
  version: string;
  roles: TemplateRole[];
  fields: TemplateField[];
  tokens: TemplateToken[];
  tags: string[];
  content_placeholders: Array<{ uuid: string; name: string; block_id: string }>;
  pricing?: { tables: Array<{ name: string; data_merge: boolean; columns: string[] }> };
}

async function getTemplateDetails(templateId: string): Promise<TemplateDetails> {
  const response = await fetch(
    `https://api.pandadoc.com/public/v1/templates/${templateId}/details`,
    {
      headers: { 'Authorization': `API-Key ${apiKey}` },
    }
  );

  if (!response.ok) {
    throw new PandaDocError(response.status, await response.json());
  }

  return response.json();
}
```

### Step 3: Template Field Discovery

Generate a utility that enumerates all fillable fields and their types for a given template:

```typescript
interface DiscoveredField {
  name: string;
  title: string;
  type: string;
  role: string;
  required: boolean;
  placeholder?: string;
}

interface DiscoveredToken {
  name: string;
  currentValue: string;
}

interface TemplateDiscovery {
  templateId: string;
  templateName: string;
  roles: Array<{
    name: string;
    signingOrder: number;
    preassigned: boolean;
    preassignedEmail?: string;
  }>;
  fields: DiscoveredField[];
  tokens: DiscoveredToken[];
  pricingTables: Array<{ name: string; columns: string[] }>;
  contentPlaceholders: Array<{ name: string }>;
}

async function discoverTemplate(templateId: string): Promise<TemplateDiscovery> {
  const details = await getTemplateDetails(templateId);

  return {
    templateId: details.id,
    templateName: details.name,
    roles: details.roles.map(r => ({
      name: r.name,
      signingOrder: r.signing_order,
      preassigned: r.preassigned_person !== null,
      preassignedEmail: r.preassigned_person?.email,
    })),
    fields: details.fields.map(f => ({
      name: f.name,
      title: f.title || f.name,
      type: f.type,
      role: f.assigned_to.role,
      required: true, // Default assumption; PandaDoc doesn't expose required flag via API
      placeholder: f.placeholder,
    })),
    tokens: details.tokens.map(t => ({
      name: t.name,
      currentValue: t.value,
    })),
    pricingTables: details.pricing?.tables.map(t => ({
      name: t.name,
      columns: t.columns,
    })) || [],
    contentPlaceholders: details.content_placeholders.map(cp => ({
      name: cp.name,
    })),
  };
}

// Pretty-print discovery results for debugging
function printTemplateDiscovery(discovery: TemplateDiscovery): void {
  console.log(`\nTemplate: ${discovery.templateName} (${discovery.templateId})`);
  console.log(`${'='.repeat(60)}`);

  console.log(`\nRoles (${discovery.roles.length}):`);
  for (const role of discovery.roles) {
    const preassigned = role.preassigned ? ` [preassigned: ${role.preassignedEmail}]` : '';
    console.log(`  ${role.signingOrder}. ${role.name}${preassigned}`);
  }

  console.log(`\nTokens (${discovery.tokens.length}):`);
  for (const token of discovery.tokens) {
    console.log(`  {{ ${token.name} }}${token.currentValue ? ` = "${token.currentValue}"` : ''}`);
  }

  console.log(`\nFields (${discovery.fields.length}):`);
  for (const field of discovery.fields) {
    console.log(`  [${field.type}] ${field.name} (${field.title}) -> ${field.role}`);
  }

  if (discovery.pricingTables.length > 0) {
    console.log(`\nPricing Tables (${discovery.pricingTables.length}):`);
    for (const table of discovery.pricingTables) {
      console.log(`  ${table.name}: [${table.columns.join(', ')}]`);
    }
  }

  if (discovery.contentPlaceholders.length > 0) {
    console.log(`\nContent Placeholders (${discovery.contentPlaceholders.length}):`);
    for (const cp of discovery.contentPlaceholders) {
      console.log(`  ${cp.name}`);
    }
  }
}
```

### Step 4: Template-to-Document Field Mapping Helpers

Generate reusable mapping utilities:

```typescript
interface FieldMappingConfig {
  templateId: string;
  tokenMappings: Record<string, string | ((data: any) => string)>;
  fieldMappings: Record<string, string | ((data: any) => any)>;
  recipientMapping: (data: any) => Recipient[];
}

function createDocumentMapper(config: FieldMappingConfig) {
  return {
    async validate(data: Record<string, any>): Promise<string[]> {
      const errors: string[] = [];
      const template = await discoverTemplate(config.templateId);

      // Check required tokens are mapped
      for (const token of template.tokens) {
        const mapping = config.tokenMappings[token.name];
        if (!mapping) {
          errors.push(`Token "${token.name}" is not mapped`);
        } else if (typeof mapping === 'string' && data[mapping] == null) {
          errors.push(`Token "${token.name}" mapped to "${mapping}" but value is null/undefined`);
        }
      }

      // Check field mappings match template fields
      for (const field of template.fields) {
        const mapping = config.fieldMappings[field.name];
        if (!mapping) {
          errors.push(`Field "${field.name}" (${field.type}) is not mapped`);
        }
      }

      // Warn about extra mappings that don't match template
      const templateFieldNames = new Set(template.fields.map(f => f.name));
      for (const mappedField of Object.keys(config.fieldMappings)) {
        if (!templateFieldNames.has(mappedField)) {
          errors.push(`Mapped field "${mappedField}" does not exist in template (field names are case-sensitive)`);
        }
      }

      const templateTokenNames = new Set(template.tokens.map(t => t.name));
      for (const mappedToken of Object.keys(config.tokenMappings)) {
        if (!templateTokenNames.has(mappedToken)) {
          errors.push(`Mapped token "${mappedToken}" does not exist in template`);
        }
      }

      return errors;
    },

    mapToDocument(data: Record<string, any>, documentName: string): CreateDocumentParams {
      const tokens = Object.entries(config.tokenMappings).map(([tokenName, source]) => ({
        name: tokenName,
        value: typeof source === 'function' ? source(data) : String(data[source] ?? ''),
      }));

      const fields: Record<string, { value: any }> = {};
      for (const [fieldName, source] of Object.entries(config.fieldMappings)) {
        const value = typeof source === 'function' ? source(data) : data[source];
        if (value != null) {
          fields[fieldName] = { value };
        }
      }

      return {
        templateUuid: config.templateId,
        name: documentName,
        recipients: config.recipientMapping(data),
        tokens,
        fields,
      };
    },
  };
}

// Usage example:
const salesAgreementMapper = createDocumentMapper({
  templateId: 'tpl_abc123def456',
  tokenMappings: {
    'Client.Name': 'clientName',
    'Client.Company': 'companyName',
    'Client.Address': (data) => `${data.street}, ${data.city}, ${data.state} ${data.zip}`,
    'Contract.Date': (data) => new Date(data.startDate).toLocaleDateString(),
    'Contract.Value': (data) => `$${data.totalValue.toLocaleString()}`,
  },
  fieldMappings: {
    'payment_terms': 'paymentTerms',
    'auto_renew': (data) => Boolean(data.autoRenew),
    'start_date': 'startDate',
  },
  recipientMapping: (data) => [{
    email: data.signerEmail,
    first_name: data.signerFirstName,
    last_name: data.signerLastName,
    role: 'Client',
    signing_order: 1,
  }],
});
```

### Step 5: Local Template Registry / Cache

Generate a caching layer to reduce API calls:

```typescript
interface CachedTemplate {
  details: TemplateDetails;
  discovery: TemplateDiscovery;
  cachedAt: number;
}

class TemplateRegistry {
  private cache = new Map<string, CachedTemplate>();
  private readonly ttlMs: number;

  constructor(ttlMs = 60 * 60 * 1000) { // Default: 1 hour cache
    this.ttlMs = ttlMs;
  }

  async getTemplate(templateId: string, forceRefresh = false): Promise<TemplateDetails> {
    const cached = this.cache.get(templateId);

    if (cached && !forceRefresh && Date.now() - cached.cachedAt < this.ttlMs) {
      return cached.details;
    }

    const details = await getTemplateDetails(templateId);
    const discovery = await discoverTemplate(templateId);

    this.cache.set(templateId, {
      details,
      discovery,
      cachedAt: Date.now(),
    });

    return details;
  }

  async getDiscovery(templateId: string, forceRefresh = false): Promise<TemplateDiscovery> {
    const cached = this.cache.get(templateId);

    if (cached && !forceRefresh && Date.now() - cached.cachedAt < this.ttlMs) {
      return cached.discovery;
    }

    // Calling getTemplate will populate the cache
    await this.getTemplate(templateId, forceRefresh);
    return this.cache.get(templateId)!.discovery;
  }

  async preload(templateIds: string[]): Promise<void> {
    // Load multiple templates with rate limit awareness
    for (const id of templateIds) {
      await this.getTemplate(id);
      await delay(200); // Gentle rate limiting
    }
  }

  invalidate(templateId: string): void {
    this.cache.delete(templateId);
  }

  invalidateAll(): void {
    this.cache.clear();
  }

  getCacheStats() {
    const entries = Array.from(this.cache.values());
    return {
      size: this.cache.size,
      oldestEntry: entries.length > 0
        ? new Date(Math.min(...entries.map(e => e.cachedAt)))
        : null,
      newestEntry: entries.length > 0
        ? new Date(Math.max(...entries.map(e => e.cachedAt)))
        : null,
    };
  }
}

// Singleton registry for the application
export const templateRegistry = new TemplateRegistry();
```

## Tool Access

This skill requires the following tools:
- **Read** — To inspect existing service layers and data models
- **Write** — To create template management modules
- **Edit** — To integrate with existing code
- **Bash** — To verify API connectivity and test template fetching
- **Glob** — To find existing template-related code
- **Grep** — To search for template UUID references in the codebase

## Guardrails

- Cache template details to avoid excessive API calls (templates change infrequently)
- Field names are case-sensitive — always validate mappings against the actual template
- Handle pagination properly when listing templates (default page size is 50, max is 100)
- Include rate limiting when fetching multiple templates in sequence
- Template IDs are UUIDs — validate the format before making API calls
- Warn users when their field mappings don't match the template's actual fields
- Never hardcode template UUIDs in production code — use configuration or database references

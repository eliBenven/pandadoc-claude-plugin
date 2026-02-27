---
description: "Generate code to create, send, and track a PandaDoc document from a template UUID"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# /pandadoc-template [uuid]

Generate complete code for creating a document from a PandaDoc template, including recipient setup, token population, field mapping, and the full draft-to-completion lifecycle.

## Behavior

1. **Template Discovery**: If a UUID is provided, generate code that targets that specific template. If no UUID is provided:
   - Check if a PandaDoc service module already exists in the project
   - Generate code with a placeholder UUID and clear instructions on where to find template UUIDs
   - Include a helper function to list available templates for discovery

2. **Detect Project Stack**: Inspect the project to determine the language and framework (same detection logic as `/pandadoc-setup`). Generate code in the matching language.

3. **Generate Document Creation Code**:

   ### Request Payload Structure
   ```
   POST https://api.pandadoc.com/public/v1/documents
   {
     "name": "Document Name",
     "template_uuid": "<template-uuid>",
     "recipients": [
       {
         "email": "signer@example.com",
         "first_name": "Jane",
         "last_name": "Doe",
         "role": "Signer",
         "signing_order": 1
       }
     ],
     "tokens": [
       { "name": "Client.Name", "value": "Acme Corp" },
       { "name": "Contract.Date", "value": "2026-01-15" }
     ],
     "fields": {
       "field_name": { "value": "field_value" }
     },
     "metadata": {
       "internal_id": "your-reference-id"
     },
     "tags": ["auto-generated"]
   }
   ```

4. **Recipient Configuration**: Generate typed recipient objects with:
   - `email` (required) — Recipient's email address
   - `first_name` (required) — First name
   - `last_name` (required) — Last name
   - `role` (required) — Must match a role defined in the template
   - `signing_order` (optional) — Order for sequential signing
   - `delivery_methods` (optional) — Override delivery method per recipient

5. **Token Population**: Generate helper functions for mapping application data to PandaDoc tokens:
   - Accept a data object and a token mapping configuration
   - Handle date formatting, currency formatting, and null/undefined values
   - Validate required tokens before submission

6. **Field Mapping**: Generate code that:
   - Maps application data fields to PandaDoc document fields
   - Handles different field types (text, checkbox, date, dropdown, initials)
   - Validates field values match expected types
   - Logs warnings for unmapped fields

7. **Document Lifecycle Management**: Generate the full lifecycle flow:
   ```
   Create (draft) --> Send --> [Viewed] --> Completed
                                       --> Declined
                                       --> Voided
   ```
   - `createDocument()` — POST to create document in draft status
   - `sendDocument(id)` — POST to send the document to recipients
   - `getStatus(id)` — GET to poll current status
   - `onCompleted(id, callback)` — Hook for when document is completed (via polling or webhook)

8. **Batch Document Creation**: Generate a batch creation utility:
   - Accept an array of recipient/data objects
   - Create documents sequentially with configurable delay (respect rate limits)
   - Return results array with document IDs and statuses
   - Handle partial failures gracefully

9. **Error Handling**: Include error handling for:
   - `400` — Invalid template fields or recipient data
   - `401` — Expired or invalid API key
   - `404` — Template UUID not found
   - `429` — Rate limited (implement exponential backoff)
   - Template field name mismatches (case-sensitive)

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `uuid`   | No       | PandaDoc template UUID to generate code for |

## Examples

```
/pandadoc-template
/pandadoc-template tpl_abc123def456
/pandadoc-template tpl_abc123def456
```

## Output

Generate production-ready code files that:
- Follow the project's existing code style and patterns
- Include TypeScript types / Python type hints / PHP docblocks as appropriate
- Include inline documentation explaining each step
- Are immediately functional with valid API credentials
- Include example usage in comments or a separate example file

# Skill: PandaDoc Embedded Signing

## Description

Generate code for embedded document signing sessions. Covers backend session creation, frontend iframe integration with postMessage event handling, redirect-based signing as an alternative, session expiry management, and mobile-responsive signing UI.

## When to Use

- User wants to embed PandaDoc signing directly in their application
- User asks about "embedded signing", "inline signing", or "iframe signing"
- User needs to create signing links or signing sessions
- User wants to avoid redirecting users to PandaDoc's hosted signing page

## Prerequisites

- Document must already be created and in `document.sent` status
- PandaDoc plan must support embedded signing (Business or Enterprise)
- Recipient email used in session creation must match the document recipient exactly

## Instructions

### Step 1: Backend — Create Signing Session

Generate the backend endpoint that creates a signing session.

**API Call:**
```
POST https://api.pandadoc.com/public/v1/documents/{document_id}/session
Authorization: API-Key {key}
Content-Type: application/json

{
  "recipient": "signer@example.com",
  "lifetime": 900
}
```

**Response:**
```json
{
  "id": "session-uuid",
  "expires_at": "2026-01-15T11:00:00.000Z",
  "urls": [
    "https://app.pandadoc.com/s/session-token"
  ]
}
```

**Node.js/Express Example:**

```typescript
import { Request, Response } from 'express';
import { PandaDocService } from '../services/pandadoc';

const pandadoc = new PandaDocService();

interface CreateSessionRequest {
  documentId: string;
  recipientEmail: string;
  redirectUrl?: string;
  lifetime?: number; // Session lifetime in seconds (default: 900 = 15 min)
}

async function createSigningSession(req: Request, res: Response) {
  try {
    const { documentId, recipientEmail, redirectUrl, lifetime } = req.body as CreateSessionRequest;

    // Validate document is in correct state
    const doc = await pandadoc.getDocumentStatus(documentId);
    if (doc.status !== 'document.sent' && doc.status !== 'document.viewed') {
      return res.status(409).json({
        error: 'Document must be in sent or viewed status for signing',
        currentStatus: doc.status,
      });
    }

    // Create the signing session
    const session = await pandadoc.createSigningSession(documentId, {
      recipient: recipientEmail,
      lifetime: lifetime || 900, // 15 minutes default
    });

    // Return the signing URL
    res.json({
      sessionId: session.id,
      signingUrl: session.urls[0],
      expiresAt: session.expires_at,
      // If redirect URL provided, append it to the signing URL
      embeddedUrl: redirectUrl
        ? `${session.urls[0]}?redirect_uri=${encodeURIComponent(redirectUrl)}`
        : session.urls[0],
    });
  } catch (error: any) {
    if (error.statusCode === 404) {
      return res.status(404).json({ error: 'Document not found' });
    }
    if (error.statusCode === 409) {
      return res.status(409).json({
        error: 'Cannot create signing session. Verify document status and recipient email.',
      });
    }
    console.error('Failed to create signing session:', error);
    res.status(500).json({ error: 'Failed to create signing session' });
  }
}
```

**Python/FastAPI Example:**

```python
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel, EmailStr
from services.pandadoc import PandaDocService

router = APIRouter()
pandadoc = PandaDocService()

class CreateSessionRequest(BaseModel):
    document_id: str
    recipient_email: EmailStr
    redirect_url: str | None = None
    lifetime: int = 900

@router.post("/api/pandadoc/documents/{document_id}/session")
async def create_signing_session(document_id: str, body: CreateSessionRequest):
    doc = await pandadoc.get_document_status(document_id)
    if doc["status"] not in ("document.sent", "document.viewed"):
        raise HTTPException(status_code=409, detail=f"Document status is {doc['status']}")

    session = await pandadoc.create_signing_session(
        document_id=document_id,
        recipient=body.recipient_email,
        lifetime=body.lifetime,
    )

    return {
        "session_id": session["id"],
        "signing_url": session["urls"][0],
        "expires_at": session["expires_at"],
    }
```

### Step 2: Frontend — iframe Integration

Generate frontend code for embedding the signing experience.

**React Component:**

```tsx
import React, { useEffect, useRef, useState, useCallback } from 'react';

interface EmbeddedSigningProps {
  signingUrl: string;
  onComplete?: () => void;
  onDecline?: () => void;
  onSessionExpired?: () => void;
  onError?: (error: string) => void;
  width?: string;
  height?: string;
  className?: string;
}

type SigningStatus = 'loading' | 'ready' | 'signing' | 'completed' | 'declined' | 'expired' | 'error';

export function EmbeddedSigning({
  signingUrl,
  onComplete,
  onDecline,
  onSessionExpired,
  onError,
  width = '100%',
  height = '800px',
  className,
}: EmbeddedSigningProps) {
  const iframeRef = useRef<HTMLIFrameElement>(null);
  const [status, setStatus] = useState<SigningStatus>('loading');

  const handleMessage = useCallback((event: MessageEvent) => {
    // Only accept messages from PandaDoc
    if (!event.origin.includes('pandadoc.com')) return;

    const { type, data } = event.data || {};

    switch (type) {
      case 'session_view.document.loaded':
        setStatus('ready');
        break;

      case 'session_view.document.completed':
        setStatus('completed');
        onComplete?.();
        break;

      case 'session_view.document.declined':
        setStatus('declined');
        onDecline?.();
        break;

      case 'session_view.document.exception':
        setStatus('error');
        onError?.(data?.error || 'Unknown signing error');
        break;

      case 'session_view.session.expired':
        setStatus('expired');
        onSessionExpired?.();
        break;

      default:
        // Log unhandled events for debugging
        console.debug('PandaDoc event:', type, data);
    }
  }, [onComplete, onDecline, onSessionExpired, onError]);

  useEffect(() => {
    window.addEventListener('message', handleMessage);
    return () => window.removeEventListener('message', handleMessage);
  }, [handleMessage]);

  return (
    <div className={className} style={{ position: 'relative' }}>
      {status === 'loading' && (
        <div style={{
          position: 'absolute', inset: 0,
          display: 'flex', alignItems: 'center', justifyContent: 'center',
          backgroundColor: '#f9fafb',
        }}>
          <p>Loading document...</p>
        </div>
      )}

      {status === 'completed' && (
        <div style={{
          position: 'absolute', inset: 0,
          display: 'flex', alignItems: 'center', justifyContent: 'center',
          backgroundColor: '#f0fdf4',
        }}>
          <p>Document signed successfully.</p>
        </div>
      )}

      {status === 'expired' && (
        <div style={{
          position: 'absolute', inset: 0,
          display: 'flex', alignItems: 'center', justifyContent: 'center',
          backgroundColor: '#fef2f2',
        }}>
          <p>Signing session expired. Please refresh to continue.</p>
        </div>
      )}

      <iframe
        ref={iframeRef}
        src={signingUrl}
        width={width}
        height={height}
        style={{
          border: 'none',
          display: ['completed', 'expired'].includes(status) ? 'none' : 'block',
        }}
        allow="camera; microphone"
        title="PandaDoc Document Signing"
      />
    </div>
  );
}
```

**Usage Example:**

```tsx
function SignDocumentPage() {
  const [signingUrl, setSigningUrl] = useState<string | null>(null);

  useEffect(() => {
    async function initSession() {
      const response = await fetch('/api/pandadoc/documents/DOC_ID/session', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          documentId: 'DOC_ID',
          recipientEmail: 'signer@example.com',
        }),
      });
      const data = await response.json();
      setSigningUrl(data.signingUrl);
    }
    initSession();
  }, []);

  if (!signingUrl) return <div>Preparing document...</div>;

  return (
    <EmbeddedSigning
      signingUrl={signingUrl}
      onComplete={() => {
        console.log('Document signed!');
        // Navigate to success page, update database, etc.
      }}
      onDecline={() => {
        console.log('Signer declined');
      }}
      onSessionExpired={() => {
        console.log('Session expired — request a new one');
      }}
    />
  );
}
```

### Step 3: Redirect-Based Signing Flow

Generate an alternative flow for cases where iframe embedding isn't suitable:

```typescript
// Backend: Create session with redirect URL
async function createRedirectSigningSession(
  documentId: string,
  recipientEmail: string,
  redirectUrl: string // URL to redirect to after signing
): Promise<string> {
  const session = await pandadoc.createSigningSession(documentId, {
    recipient: recipientEmail,
    lifetime: 900,
  });

  // Append redirect URI to the signing URL
  const signingUrl = new URL(session.urls[0]);
  signingUrl.searchParams.set('redirect_uri', redirectUrl);

  return signingUrl.toString();
}

// Frontend: Redirect user to signing URL
function redirectToSigning(signingUrl: string) {
  window.location.href = signingUrl;
}

// Backend: Handle redirect callback
// GET /api/pandadoc/signing/callback?document_id=xxx&event=completed
async function handleSigningCallback(req: Request, res: Response) {
  const { document_id, event } = req.query;

  if (event === 'completed') {
    // Update your database, send notifications, etc.
    await markDocumentSigned(document_id as string);
    res.redirect('/documents/signed?success=true');
  } else if (event === 'declined') {
    res.redirect('/documents/signed?declined=true');
  } else {
    res.redirect('/documents');
  }
}
```

### Step 4: Session Expiry Handling

Generate session expiry management:

```typescript
class SigningSessionManager {
  private sessionTimers: Map<string, NodeJS.Timeout> = new Map();

  async createSession(
    documentId: string,
    recipientEmail: string,
    options: { lifetime?: number; onExpiry?: () => void } = {}
  ) {
    const lifetime = options.lifetime || 900; // 15 minutes

    const session = await pandadoc.createSigningSession(documentId, {
      recipient: recipientEmail,
      lifetime,
    });

    // Set up expiry timer (warn 60 seconds before expiry)
    const warningTimeout = (lifetime - 60) * 1000;
    if (warningTimeout > 0) {
      const timer = setTimeout(() => {
        options.onExpiry?.();
      }, warningTimeout);
      this.sessionTimers.set(session.id, timer);
    }

    return {
      ...session,
      refreshSession: () => this.refreshSession(documentId, recipientEmail, options),
    };
  }

  async refreshSession(
    documentId: string,
    recipientEmail: string,
    options: { lifetime?: number; onExpiry?: () => void } = {}
  ) {
    // Create a new session when the current one expires or is about to expire
    return this.createSession(documentId, recipientEmail, options);
  }

  cleanup(sessionId: string) {
    const timer = this.sessionTimers.get(sessionId);
    if (timer) {
      clearTimeout(timer);
      this.sessionTimers.delete(sessionId);
    }
  }
}
```

### Step 5: Mobile-Responsive Signing UI

Generate responsive container styles:

```css
/* Responsive embedded signing container */
.pandadoc-signing-container {
  position: relative;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0;
  background: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.pandadoc-signing-container iframe {
  width: 100%;
  border: none;
  display: block;
}

/* Desktop */
@media (min-width: 1024px) {
  .pandadoc-signing-container iframe {
    height: 800px;
  }
}

/* Tablet */
@media (min-width: 768px) and (max-width: 1023px) {
  .pandadoc-signing-container iframe {
    height: 700px;
  }
}

/* Mobile */
@media (max-width: 767px) {
  .pandadoc-signing-container {
    border-radius: 0;
    box-shadow: none;
  }

  .pandadoc-signing-container iframe {
    height: calc(100vh - 120px);
    min-height: 500px;
  }
}

/* Full-screen mobile signing (alternative) */
.pandadoc-signing-fullscreen {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: #ffffff;
}

.pandadoc-signing-fullscreen iframe {
  width: 100%;
  height: 100%;
  border: none;
}

.pandadoc-signing-fullscreen .close-button {
  position: absolute;
  top: 8px;
  right: 8px;
  z-index: 10000;
  background: #ffffff;
  border: 1px solid #d1d5db;
  border-radius: 50%;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

/* Loading states */
.pandadoc-signing-loading {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  color: #6b7280;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

/* Status overlays */
.pandadoc-signing-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.pandadoc-signing-overlay.success {
  background: #f0fdf4;
  color: #166534;
}

.pandadoc-signing-overlay.error {
  background: #fef2f2;
  color: #991b1b;
}

.pandadoc-signing-overlay.expired {
  background: #fffbeb;
  color: #92400e;
}
```

## Tool Access

This skill requires the following tools:
- **Read** — To inspect existing frontend code and project structure
- **Write** — To create signing components and backend routes
- **Edit** — To integrate with existing pages and routes
- **Bash** — To verify dependencies are installed
- **Glob** — To find frontend component directories
- **Grep** — To find existing signing-related code

## Guardrails

- Document must be in `document.sent` or `document.viewed` status before creating a signing session
- Recipient email must exactly match the email used when the document was created
- Session lifetime defaults to 900 seconds (15 minutes) — do not set excessively long lifetimes
- Always handle session expiry gracefully in the frontend
- Include Content Security Policy (CSP) notes — the iframe source must be allowed in CSP headers
- Never expose the API key to the frontend — session creation must happen on the backend
- Test iframe embedding in a secure context (HTTPS) as browsers may block mixed content

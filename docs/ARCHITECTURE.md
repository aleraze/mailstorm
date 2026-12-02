# Architecture (public overview)

This document describes **boundaries and responsibilities** only.  
It intentionally omits routes, schemas, prompt/config internals, and deployment secrets.

## Goals

1. Keep mail credentials off the browser after setup.
2. Prefer on-demand IMAP over heavy continuous sync unless configured otherwise.
3. Make multi-account UX first-class (rail + unified views).
4. Stay deployable as a small Docker stack on a single VPS.

## Components

### Web client
- Server-rendered shell (Astro) with interactive islands (React).
- Talks only to the public API origin (no direct IMAP from the browser).

### API
- Session authentication for the UI.
- Mail operations proxied to providers.
- Admin endpoints for user lifecycle.

### Persistence
- **Postgres:** accounts, mailbox metadata, app users.
- **Redis:** ephemeral session/rate-limit state.

### Secrets
- Provider passwords / refresh tokens stored encrypted under a host `MASTER_KEY`.
- Key material never belongs in the public showcase.

### Providers
- Generic IMAP/SMTP.
- Optional Google / Microsoft OAuth connect flows.

## Trust boundaries

```
[ Untrusted browser ]
        |
   HTTPS + cookie
        |
[ API trust zone ] ---- encrypted secrets ----> [ Vault ]
        |
   IMAP/SMTP/OAuth
        |
[ External mail providers ]
```

## What is *not* published

- Source trees (`apps/*`, `packages/*`)
- `.env` / compose secrets
- Database dumps
- Real message corpora or production screenshots with PII

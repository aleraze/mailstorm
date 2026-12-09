# Mailstorm

**Self-hosted multi-account webmail** — Thunderbird-class UX in the browser.  
Not a mail server: connects to your existing IMAP/SMTP (and Gmail / Microsoft OAuth).

> **Source availability:** Mailstorm is a **proprietary, self-hosted product**.  
> This public repository is a **product showcase** (docs + architecture + media).  
> Production source lives on private infrastructure and is **not published** here.

[![Release](https://img.shields.io/badge/status-private%20source-important)](#)
[![Stack](https://img.shields.io/badge/web-Astro%20%2B%20React-blue)](#tech-stack)
[![API](https://img.shields.io/badge/api-Hono-black)](#tech-stack)

---

## Why Mailstorm

Most “webmail” demos are either SaaS lock-in or thin IMAP wrappers. Mailstorm is built for operators who want:

- **Multi-account rail** (Thunderbird-style) + unified inbox
- **On-demand IMAP** (Roundcube-like fetch, not a full sync monster by default)
- **OAuth** for Google / Microsoft + classic IMAP/SMTP for any provider
- **Self-hosted** control: credentials encrypted at rest, your Postgres/Redis, your domain

Ideal for agencies, MSPs, and freelancers who need a serious client without handing mail to a third-party SaaS.

---

## Screenshots

![Mailstorm inbox](./screenshots/01-inbox.png)


Scrubbed UI captures will live in [`screenshots/`](./screenshots/).  
Personal addresses/names are blurred in the captures below.



| Area | File |
|------|------|
| Account rail + inbox | `screenshots/01-inbox.png` |
| Composer | `screenshots/02-compose.png` *(coming)* |
| Settings / OAuth connect | `screenshots/03-settings.png` *(coming)* |

---

## High-level architecture

```mermaid
flowchart LR
  Browser["Browser PWA<br/>Astro + React islands"]
  API["API<br/>Hono"]
  PG[(Postgres)]
  Redis[(Redis)]
  Vault["Secrets vault<br/>AES-256-GCM"]
  IMAP["IMAP / SMTP<br/>providers"]
  OAuth["Google / Microsoft<br/>OAuth"]

  Browser -->|HTTPS + session cookie| API
  API --> PG
  API --> Redis
  API --> Vault
  API --> IMAP
  API --> OAuth
```

### Building blocks (conceptual)

| Layer | Role |
|-------|------|
| **Web** | Astro 5 + React 19 islands, PWA shell |
| **API** | Hono gateway: auth, mail ops, admin |
| **Data** | Postgres (accounts/meta) + Redis (sessions / rate limits) |
| **Mail protocol** | IMAP fetch + SMTP send |
| **Crypto** | Master-key vault for credentials & OAuth tokens |
| **Edge** | nginx + CSP in production images |

---

## Feature highlights

- Multi-account sidebar + unified mailbox views  
- Connect Gmail / Microsoft via OAuth, or any IMAP/SMTP  
- Credential & token encryption at rest  
- HttpOnly sessions + CSRF on mutating API calls  
- HTML mail sanitization + sandboxed rendering  
- Admin user management  
- Docker-oriented deployment on your own VPS / cluster  

---

## Tech stack

- **Frontend:** Astro, React, PWA  
- **Backend:** TypeScript, Hono  
- **Store:** PostgreSQL, Redis  
- **Mail:** IMAP + SMTP clients  
- **Ops:** Docker Compose, nginx  

Exact package versions and implementation details remain private.

---

## Licensing & access

| What | Where |
|------|--------|
| Public docs / architecture / media | **This repo** |
| Application source & internal tooling | **Private self-hosted Git** |
| Commercial / demo access | Contact via Upwork / project inquiry |

Unauthorized redistribution of the product source is not permitted.

---

## Status

Actively developed and operated in production-like self-hosted environments.  
Public releases here track **product milestones** (docs & demos), not source drops.

**Current public tag:** see [Releases](../../releases).

---

## Contact

Looking for a self-hosted webmail build, white-label client, or IMAP/OAuth integration work?  
Reach out on **Upwork** or open a GitHub Discussion on this showcase repo.

---

<sub>Powered by [ITS Information Technology Servizi](https://itsos.it)</sub>

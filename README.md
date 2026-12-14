<p align="center">
  <img src="docs/screenshots/landing-dark.webp" alt="AIR3 Social Studio — brand workspaces and editorial review" width="100%">
</p>

<p align="center">
  <strong>Think. Create. Publish. Leave your mark.</strong><br>
  <em>AI-assisted publishing with brand sources and human approval · Paper &amp; Graphite v0.2.0</em>
</p>

<p align="center">
  <a href="#quickstart"><strong>🚀 Quickstart</strong></a> ·
  <a href="readmeIT.MD"><strong>🇮🇹 Documentazione in Italiano (readmeIT.MD)</strong></a> ·
  <a href="#at-a-glance">At a glance</a> ·
  <a href="#superadmin-access">Superadmin</a> ·
  <a href="#google-login-setup">Google Login Setup</a> ·
  <a href="#bilingual-ui">Bilingual UI</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#multi-agent-system">AI Agents</a> ·
  <a href="#channel-hub--oauth-support">Channels & OAuth</a> ·
  <a href="#enterprise-security">Security</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v0.2.0%20Paper%20%26%20Graphite-black?style=flat-square" alt="Version 0.2.0">
  <img src="https://img.shields.io/badge/Runtime%20Dependencies-0%20(Pure%20ESM)-success?style=flat-square" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/Tests-115%20TAP%20Passed-blue?style=flat-square" alt="Tests">
  <img src="https://img.shields.io/badge/Runtime-Node.js%2022.16%2B-forestgreen?style=flat-square" alt="Node 22">
  <img src="https://img.shields.io/badge/Storage-SQLite%20WAL-critical?style=flat-square" alt="SQLite WAL">
  <img src="https://img.shields.io/badge/Ingress-HTTPS%20Reverse%20Proxy-orange?style=flat-square" alt="Reverse Proxy">
  <img src="https://img.shields.io/badge/UI-Bilingual%20(IT%20%2F%20EN)-blueviolet?style=flat-square" alt="Bilingual">
  <img src="https://img.shields.io/badge/License-0xfunboy%20Non--Commercial%20v1.1-purple?style=flat-square" alt="License">
</p>

---

> [!NOTE]
> [Documentazione in italiano](readmeIT.MD) · [Package version](package.json) · [Validation record](docs/VALIDATION.md)

---

## Executive Summary

**AIR3 Social Studio** is a self-hosted editorial workspace for teams managing several brands. Editors draft posts using approved brand sources, review the text and media, and decide what goes out on each channel. The interface supports Italian and English.

**What happens after review?** A human approves a specific version of a post. The [publishing worker](src/core/worker.ts) checks that the scheduled content still matches that approval before sending it. If a provider may have accepted a post but the response is unclear, the job enters `UNCERTAIN` for manual reconciliation. This helps avoid duplicate posts.

---

## At a glance

- **Brand memory** combines text matching and optional embeddings. [Retrieval](src/rag/index.ts) filters by workspace, brand, role, channel, approval and validity before ranking sources.
- **Six editorial roles** help plan campaigns, write copy, brief designers, check drafts and interpret results. Editors can review the output of each step.
- **Publishing** uses direct channel adapters or Postiz. The [channel matrix](docs/SOCIAL_CLIENTS.md) covers 20 channel types, including messaging integrations.
- **Deployment** uses Node.js 22.16+, built-in SQLite with WAL journaling and zero runtime npm dependencies. TypeScript build dependencies are vendored for offline installation. FFmpeg and ffprobe handle local media processing.
- **Administration** includes individual and shared OAuth connections, a configurable installation administrator, and separate workspaces. Provider credentials are encrypted. The database also stores readable editorial content.
- **Paper & Graphite** offers light and dark palettes, illustrated screens and responsive layouts.

---

## Visual Experience

Start with the campaign overview, prepare a draft in the editorial wizard, then review the connected accounts for each workspace.

<p align="center">
  <img src="docs/screenshots/overview-dark.webp" alt="AIR3 Social Studio — Executive Overview & Performance Hub" width="100%">
  <em>Executive Overview: Campaign pacing, cross-platform reach, engagement metrics, and pending approval queues.</em>
</p>

<br>

<p align="center">
  <img src="docs/screenshots/wizard-social-dark.webp" alt="AIR3 Social Studio — Editorial Wizard" width="100%">
  <em>Editorial Wizard: Multi-channel scheduling, asset synthesis, brand guideline verification, and reviewer feedback.</em>
</p>

<br>

<p align="center">
  <img src="docs/screenshots/accounts-dark.webp" alt="AIR3 Social Studio — Connected Channels & Token Vault" width="100%">
  <em>Account & Channel Governance: Individual workspace connections alongside shared enterprise OAuth apps.</em>
</p>

<br>

<p align="center">
  <img src="docs/screenshots/admin-shared-oauth-dark.webp" alt="AIR3 Social Studio — Enterprise Shared OAuth" width="49%">
  <img src="docs/screenshots/google-configuration-dark.webp" alt="AIR3 Social Studio — Google Identity Federation" width="49%">
  <br>
  <em>Left: Centralized enterprise OAuth application vault. Right: Google Identity & OIDC Federation setup.</em>
</p>

<br>

<p align="center">
  <img src="docs/screenshots/landing-light.webp" alt="AIR3 Social Studio — Light Palette" width="65%">
  <em>Adaptive Design: Paper & Graphite light palette and responsive layout optimized for handheld devices.</em>
</p>

---

## Superadmin Access

The bootstrap account and addresses configured in `SUPERADMIN_EMAIL` are eligible for installation administration. Provision a local account, invite the user or use verified Google sign-in. Password login requires an existing account.

The [authentication service](src/core/auth.ts) checks that the account is verified and enabled before adding the site administrator role and assigning admin membership across existing workspaces. Site administration and workspace membership are separate records.

---

## Google Login Setup

To enable **Sign in with Google** across your deployment:

1. Open the [Google Cloud Console Credentials Page](https://console.cloud.google.com/apis/credentials).
2. Configure the **OAuth consent screen** (User type: *External* or *Internal*).
3. Click **Create Credentials → OAuth client ID** and select **Application type: Web application**.
4. Configure the URIs:
   - **Authorized JavaScript origins:**
     - `https://studio.yourdomain.com` (your public HTTPS domain)
     - *(Optional for local development)*: `http://127.0.0.1:3100`
   - **Authorized redirect URIs (Must match exactly):**
     - `https://studio.yourdomain.com/oauth/google/callback`
     - *(Optional for local development)*: `http://127.0.0.1:3100/oauth/google/callback`
5. Save the generated **Client ID** and **Client Secret**.
6. Supply credentials to AIR3 Social Studio using either method:
   - **Method A (Web Dashboard):** Log in as Superadmin at your deployment URL → navigate to **Administration → Google Sign-In** → enter keys and Save.
   - **Method B (Environment File):** Add them to `.env`:
     ```env
     GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
     GOOGLE_CLIENT_SECRET=GOCSPX-your-client-secret
     ```
     and restart the server.

Google sign-in uses the same [account eligibility checks](#superadmin-access) as local sign-in.

---

## Bilingual UI

AIR3 Social Studio features native **Italian and English** support:

- **Flag Selector**: A discrete flag toggle button (`🇮🇹 IT` / `🇬🇧 EN`) is positioned in the top navigation header next to the Dark/Light theme switch across the public landing page, authentication views, and the internal studio shell.
- **Browser Language Detection**: When a user first opens the application:
  - If the browser language begins with `it` (e.g. `it-IT`, `it-CH`), the interface displays in **Italian**.
  - If the browser language is unidentified or any other language (e.g. `en`, `fr`, `de`), the interface defaults to **English**.
- **Instant Client-Side Switching**: Selecting a language immediately updates all UI labels, navigation menus, command palette entries, modal dialogs, and status badges without losing active application state or requiring a page reload. Choices are persisted in `localStorage`.

---

## Quickstart

### 1. Prerequisites

- **OS:** Linux (Ubuntu 22.04+ / Debian 12+ recommended), macOS, or Docker
- **Runtime:** Node.js 22.16+ (LTS)
- **Media Engine:** FFmpeg & ffprobe (for dynamic carousel and slideshow rendering)
- **System Fonts:** DejaVu Sans / FreeFont (e.g. `apt-get install -y ffmpeg fonts-dejavu-core`)

### 2. Local Setup & Build

All build dependencies (`typescript`, `@types/node`, `undici-types`) are vendored locally in `vendor/` as offline tarballs.

```bash
# 1. Navigate to project root
cd air3-social-studio

# 2. Link offline vendor dependencies & build TypeScript
npm ci --offline --ignore-scripts
npm run build

# 3. Initialize configuration & encryption keys
node scripts/setup.mjs --email admin@yourdomain.com --url http://127.0.0.1:3100

# 4. Start the studio server
npm start
```

Open `http://127.0.0.1:3100`. The [setup script](scripts/setup.mjs) writes the generated key to the configuration file and displays the initial password. Follow the [backup and recovery guide](docs/OPERATIONS.md) before adding accounts.

---

## HTTPS Ingress & Reverse Proxy

AIR3 Social Studio listens on loopback `http://127.0.0.1:3100`. In production, serve HTTPS using any modern reverse proxy (Caddy, NGINX) or secure gateway:

- **Public Endpoint:** `https://studio.yourdomain.com`
- **Internal Upstream:** `http://127.0.0.1:3100`

### Caddy (Automated TLS)

```caddy
studio.yourdomain.com {
    reverse_proxy 127.0.0.1:3100
}
```

### NGINX

```nginx
server {
    server_name studio.yourdomain.com;
    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```


---

## Architecture

The dashboard and external clients use the same application services. A persistent queue connects scheduled posts to the worker. See the [architecture guide](docs/ARCHITECTURE.md) for the approval and delivery flow.

```
                      +------------------------------------------+
                      |       Browser / Mobile Client (ESM)      |
                      |   Paper & Graphite Minimalist Frontend   |
                      |        Bilingual Engine (IT / EN)        |
                      +--------------------+---------------------+
                                           |
                                   HTTPS (Port 443)
                                           |
                      +--------------------+---------------------+
                      |       HTTPS Ingress / Reverse Proxy      |
                      |          studio.yourdomain.com           |
                      +--------------------+---------------------+
                                           |
                                Local Loopback (Port 3100)
                                           |
                      +--------------------+---------------------+
                      |        AIR3 HTTP / REST API Core         |
                      |   Rate Limiting - Auth - CSRF - Router   |
                      +---------+----------+----------+----------+
                                |          |          |
         +----------------------+          |          +----------------------+
         v                                 v                                 v
+------------------+             +-------------------+             +------------------+
|  Multi-Agent AI  |             |  Brand RAG Engine |             | Channel Hub &    |
| Editorial roles  |             | Text + Embeddings |             | Social Gateways  |
| Strategist       |             | Document Chunker  |             | Meta, X, LinkedIn|
| Copywriter       |             | Similarity Search |             | YouTube, TikTok  |
| Creative Dir     |             | Knowledge Vault   |             | Telegram, Discord|
| Reviewer/Analyst |             +---------+---------+             | Postiz / n8n MCP |
+--------+---------+                       |                       +--------+---------+
         |                                 |                                |
         +---------------------------------+--------------------------------+
                                           |
                      +--------------------+---------------------+
                      |      Storage & Security Subsystem        |
                      |  SQLite 3 WAL + AES-256-GCM Key Vault   |
                      |     Audit logs and publication jobs      |
                      +------------------------------------------+
```

---

## Multi-Agent System

The studio assigns six roles to different stages of the editorial workflow.

| Role | Output for review |
|---|---|
| Strategist | Campaign angle, audience, objective and call to action |
| Copywriter | Channel copy, source references and open questions |
| Creative Director | Image prompts, layout, headlines and alt text |
| Reviewer | Assessment, score and potential issues |
| Analyst | Findings, limitations and recommendations based on the available metrics |
| Planner | Calendar suggestions for authorized accounts |

Each run records the model, role, prompt version, outcome and any reported error. A reviewer’s score cannot authorize publication. See the [agent contracts](docs/ARCHITECTURE.md).

---

## Channel Hub & OAuth Support

Teams can use workspace connections or administrator-managed OAuth applications. Available formats depend on the adapter, account permissions and provider review.

| Channel | Direct adapter examples |
|---|---|
| LinkedIn profiles and pages, X, Bluesky, Mastodon | Text posts |
| Facebook Pages, Instagram, Threads | Text or media depending on the channel, including Instagram image carousels and eligible Stories |
| WhatsApp Business, Messenger, Instagram DMs | Messages and replies within the provider’s rules |
| YouTube and TikTok | Resumable MP4 upload to YouTube, photo or video publishing to TikTok |
| Pinterest, Reddit, Farcaster | Image pins, text posts and casts |
| Telegram, Discord, Twitch, Slack | Bot messages, channel posts and chat integrations |

[Postiz and direct adapter capabilities](docs/SOCIAL_CLIENTS.md) lists the available formats and limitations for each channel. A configured connection still needs a live publishing check on the intended account.

---

## Enterprise Security

AIR3 encrypts provider credentials with AES-256-GCM. Editorial content, contacts, documents, audit records and model output remain readable in SQLite. Protect the database and backups accordingly.

The [security model](SECURITY.md) describes session controls, outbound request rules, workspace permissions and the limits of the single-host deployment. The project has no independent security certification.

---

## Verification & Testing

The [0.2.0 validation record](docs/VALIDATION.md) reports **115 passing Node tests** on Linux. Local tests used SQLite, HTTP and FFmpeg. External OAuth and publishing checks used simulated provider responses. See the [release checklist](docs/RELEASE-GATE.md) for remaining live checks.

```bash
# Build and run the Node test suite, including provider contracts
npm test

# Run end-to-end integration flows
npm run test:e2e

# Type-check, build and test
npm run check
```

---

## Documentation

Comprehensive operational, architecture, and API guides are available in the [`docs/`](docs/) directory:

- [Architecture & Data Flow](docs/ARCHITECTURE.md)
- [Design & Paper & Graphite Aesthetic](docs/DESIGN.md)
- [OAuth & Provider Setup Guide](docs/OAUTH.md)
- [Model Configuration & Local LLMs](docs/MODELS.md)
- [Production Deployment & Docker](docs/DEPLOYMENT.md)
- [Operations, Backup & Migrations](docs/OPERATIONS.md)
- [REST API Reference](docs/API.md)
- [Social Clients & Capabilities Matrix](docs/SOCIAL_CLIENTS.md)
- [Security Model & Disclosure](SECURITY.md)
- [Verification & Test Results](docs/VALIDATION.md)
- [Italian Documentation (readmeIT.MD)](readmeIT.MD)

---

## License

Copyright © 2026 0xfunboy. All rights reserved.

This project is licensed under the terms of the **0xfunboy Non-Commercial License Version 1.1**.

- Non-commercial, academic, and evaluation use is freely permitted.
- Commercial operation, SaaS redistribution, and enterprise deployment require explicit written authorization from the copyright holder.

For complete license terms, refer to [LICENSE.md](LICENSE.md) and [LICENSING.md](LICENSING.md).

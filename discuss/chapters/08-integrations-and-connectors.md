# Chapter 08 — Integrations and Connectors

## 8.1 Purpose

The Integration Hub provides a single inventory of external systems connected to Zara My Digi and registered projects. It shows what each connection can actually read or change, its authorization scopes, health, last sync, and limitations.

A provider being listed does not mean it is connected or that its API supports every requested operation.

## 8.2 Integration categories

### Developer platforms
- GitHub: repositories, branches, commits, pull requests, issues, actions/workflow runs, releases, and webhooks according to granted permissions.
- AI coding environments: Codex, Claude Code, Antigravity, GitHub Copilot, and future tools through supported host-specific adapters, CLI bridges, MCP, extensions, or manual handoff.

### Google services
- Google Drive: files, folders, reports, exports, and approved knowledge sources.
- Google Sheets: daily/weekly reports, operational mirrors, and selected external data exchange.
- Google Calendar or Gmail may be considered when an explicit workflow requires them and access is authorized.

### Social platforms
- LinkedIn, Facebook, Instagram, TikTok.
- Potential uses: post idea collection, content calendar, draft storage, publishing status, analytics, and notifications.
- Publishing and account actions depend on official API access, app review, scopes, account type, and provider restrictions. Manual steps may remain necessary.

### Hosting and infrastructure
- Domain/DNS providers, hosting providers, Cloudflare, deployment platforms, database hosts, and monitoring tools.
- Initial focus may be inventory, health, links, and approved deployment visibility. Destructive changes remain gated.

### Automation and communication
- n8n webhooks and APIs.
- Email or messaging connectors.
- Generic HTTP APIs for explicitly approved services.

## 8.3 Connector contract

Each connector should declare:
- Provider and connector version.
- Authentication type.
- Granted scopes/capabilities.
- Supported read operations.
- Supported write operations.
- Webhook/event types.
- Rate limits and pagination behavior.
- Data mapping and sync cursor.
- Last success, last failure, and health.
- Required user approval or reauthorization.

## 8.4 GitHub integration

GitHub should remain the source of truth for repository data. Zara may display:
- Repositories and default branches.
- Recent commits and changed files.
- Issues and pull requests.
- Review state and comments.
- Workflow runs and artifacts where supported.
- Agent evidence links and release references.

Any write operation—creating an issue/PR, updating a file, merging, changing settings, or triggering a workflow—must have an explicit capability and appropriate approval.

## 8.5 Google Drive and Sheets

Drive should store approved artifacts and reports. Sheets can act as a reporting destination or optional mirror. A report export must include generation time, source range, and relevant source links. A sync failure must not silently imply that the destination was updated.

## 8.6 Social platform workflow

A potential content workflow:
1. Capture an idea or trend with source and timestamp.
2. Save the brief, audience, draft, and design prompt.
3. Create or link the asset.
4. Request review/approval.
5. Publish through an authorized provider adapter or manual handoff.
6. Record provider URL, publish status, and analytics if available.

Do not scrape or automate account interactions in ways that violate platform terms. Do not claim publishing occurred without provider confirmation.

## 8.7 Credential management

Store tokens and OAuth secrets in a dedicated secret manager or encrypted credential store. The database stores references, scopes, expiry metadata, and provider identity—not plaintext secrets. Show only masked values and allow revoke/disconnect.

## 8.8 Integration health

Health states should distinguish CONNECTED, DEGRADED, EXPIRED, REAUTH_REQUIRED, DISCONNECTED, RATE_LIMITED, ERROR, and UNKNOWN. Display last successful operation and next required action.

## 8.9 Related chapters

- Chapter 05 — Backend and event contracts
- Chapter 07 — Automation and Workflow Studio
- Chapter 09 — Security and approvals
- Chapter 10 — Knowledge and reporting

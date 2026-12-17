# Chapter 16 — Decisions, Risks, and Historical Context

## 16.1 Purpose

This chapter prevents suggestions from silently becoming requirements and keeps historical ideas separate from the current product.

## 16.2 Confirmed product-intent decisions

| ID | Decision | Status |
|---|---|---|
| DEC-001 | Product name is Zara My Digi | CONFIRMED |
| DEC-002 | It is a private personal digital platform | CONFIRMED |
| DEC-003 | It needs web and mobile experiences | CONFIRMED |
| DEC-004 | It coordinates multiple projects, agents, Managers, and automations | CONFIRMED |
| DEC-005 | Agents should update structured project state so manual status copying is reduced | CONFIRMED |
| DEC-006 | Each agent must have identity and scoped permissions | CONFIRMED |
| DEC-007 | Manager should react to new project events, inspect current state, and prepare next actions | CONFIRMED |
| DEC-008 | Founder approval is part of the control flow | CONFIRMED |
| DEC-009 | n8n and flexible webhook/HTTP integrations are important | CONFIRMED |
| DEC-010 | JSON import/export is desired | CONFIRMED |
| DEC-011 | MariaDB is the intended central database direction | CONFIRMED |
| DEC-012 | Google Sheets and Drive are relevant integrations | CONFIRMED |
| DEC-013 | UI-first development followed by progressive integration is the preferred approach | CONFIRMED |

These decisions confirm the product intent. They do not finalize a specific implementation library, schema, hosting provider, or release plan.

## 16.3 Proposed architecture choices

| ID | Proposal | Status |
|---|---|---|
| PROP-001 | Modular monolith backend plus worker | PROPOSED |
| PROP-002 | Central control plane plus project-local management databases | PROPOSED |
| PROP-003 | Event inbox/outbox, idempotency, and reconciliation | PROPOSED |
| PROP-004 | n8n as the first automation execution engine | PROPOSED / preferred direction |
| PROP-005 | Typed service adapters and mock-to-live UI switching | PROPOSED |
| PROP-006 | REST/OpenAPI for core API and documented event contracts | PROPOSED |
| PROP-007 | React Flow for node-based workflow UI | PROPOSED candidate |
| PROP-008 | Responsive web/PWA or React Native route | OPEN |
| PROP-009 | One pilot project before connecting all projects | PROPOSED |
| PROP-010 | Google Sheets as reporting mirror, not canonical database | PROPOSED |

## 16.4 Open decisions requiring Founder review

- Native app, PWA, or shared React Native/web implementation.
- Frontend framework and exact component system.
- Backend framework and API runtime.
- Central database hosting and backup provider.
- Whether project management data stays in each project DB or is exposed through a standard adapter.
- Agent adapter priorities and which host is the first dispatch pilot.
- n8n hosting and credential model.
- Which project becomes the first integration pilot.
- Exact real-time transport.
- Authentication/MFA approach.
- Daily briefing time, timezone, and destinations.
- Which social platform actions are read-only, draft-only, or approved for publishing.
- Knowledge search and whether vector search is actually needed.
- JSON schema version and dynamic section capability.
- Data retention and audit retention.

## 16.5 Risks and mitigations

### RISK-001 — Universal agent control assumption
Different agent tools expose different interfaces. Mitigation: capability-based adapters and manual fallback.

### RISK-002 — Conflicting source-of-truth records
Project state may diverge between project DB, Markdown, and central projection. Mitigation: declare authoritative owner per field and reconcile.

### RISK-003 — Over-centralization
Moving all project data into one central DB could create coupling and risk. Mitigation: central registry and projections; project-owned records stay local unless explicitly migrated.

### RISK-004 — Excessive automation
An incorrect trigger could repeatedly dispatch tasks or perform external writes. Mitigation: idempotency, approval policies, dry-run, bounded retries, and kill switches.

### RISK-005 — Permission leakage
An agent may see or modify another agent's data. Mitigation: server-side project and resource authorization, scoped tokens, audit, and negative tests.

### RISK-006 — Workflow security
Arbitrary GET/POST endpoints can cause SSRF or secret exfiltration. Mitigation: HTTPS, destination allowlists, credential references, request limits, and network egress controls.

### RISK-007 — Stale presence
No recent heartbeat does not prove an agent is idle. Mitigation: freshness state and explicit unknown presence.

### RISK-008 — UI-first false confidence
Mock screens may imply capabilities that are not implemented. Mitigation: visibly separate demo data and real execution status.

### RISK-009 — Integration provider limitations
Social or AI provider APIs may not expose required operations. Mitigation: verify official API capabilities and keep manual paths.

### RISK-010 — Premature infrastructure
Microservices, brokers, vector databases, or Kubernetes could increase maintenance. Mitigation: modular monolith first; add only when evidence requires it.

## 16.6 Historical Zara My Digi concept

An earlier July 2026 discussion used the name Zara My Digi for a different product concept: a 3D virtual try-on platform with an avatar, garment templates, and clothing simulation. That concept is historical and is not part of the current personal digital operating platform.

The current product direction was discussed in December 2026 and supersedes the earlier naming context for this repository's active scope. Reuse of any old technology or business concept requires a new explicit decision.

## 16.7 Change control

When the Founder approves a material decision:
1. Add a stable DEC ID.
2. Record the decision and rationale.
3. Update the relevant chapter.
4. Update the category index and table of contents if structure changes.
5. Identify affected UI, data, API, integration, and roadmap sections.
6. Record migration/compatibility needs.
7. Notify affected agents through the project workflow.

Do not silently overwrite prior decisions; mark superseded records and link the replacement.

## 16.8 Related chapters

- Chapter 01 — Product vision
- Chapter 03 — Architecture
- Chapter 13 — Roadmap
- Chapter 14 — Open-source resources

# Chapter 14 — Open-Source Resource Register

## 14.1 Purpose

This chapter records reusable open-source projects, protocols, and standards that may reduce implementation effort. A listed resource is a candidate, not an adopted dependency. Verify the current repository status, license, maintenance activity, security posture, version, and hosting requirements before selecting it.

## 14.2 UI and workflow visualization

| Resource | Use | Status |
|---|---|---|
| React Flow / @xyflow/react — https://github.com/xyflow/xyflow | Node-based workflow editor and interactive graphs | RESEARCHED candidate; UI only, not execution |
| shadcn/ui — https://github.com/shadcn-ui/ui | Composable React UI components | RESEARCHED candidate; review component licenses and implementation fit |
| Tailwind CSS — https://github.com/tailwindlabs/tailwindcss | Utility-first styling system | RESEARCHED candidate |
| TanStack Query — https://github.com/TanStack/query | Server-state fetching, caching, and synchronization | RESEARCHED candidate |
| TanStack Table — https://github.com/TanStack/table | Data-heavy agent/task/integration tables | RESEARCHED candidate |
| Storybook — https://github.com/storybookjs/storybook | Component development and UI documentation | RESEARCHED candidate |
| Playwright — https://github.com/microsoft/playwright | Browser end-to-end and responsive UI testing | RESEARCHED candidate |

## 14.3 Backend and data

| Resource | Use | Status |
|---|---|---|
| Fastify — https://github.com/fastify/fastify | Node.js API server candidate | RESEARCHED candidate |
| NestJS — https://github.com/nestjs/nest | Structured modular Node backend candidate | RESEARCHED candidate |
| Hono — https://github.com/honojs/hono | Lightweight TypeScript API candidate | RESEARCHED candidate |
| Drizzle ORM — https://github.com/drizzle-team/drizzle-orm | TypeScript SQL schema and query layer | RESEARCHED candidate |
| Prisma — https://github.com/prisma/prisma | ORM and schema tooling alternative | RESEARCHED candidate |
| MariaDB — https://github.com/MariaDB/server | Central relational database direction | Founder-intended direction; deployment/version still OPEN |
| OpenAPI — https://spec.openapis.org/oas/latest.html | HTTP API contract specification | RECOMMENDED standard |
| AsyncAPI — https://www.asyncapi.com/docs/reference/specification/latest | Event-driven API documentation | RECOMMENDED standard |

Do not adopt multiple competing frameworks without a reason. The existing project stack and the Founder's operational environment should influence the final selection.

## 14.4 Automation and integration

| Resource | Use | Status |
|---|---|---|
| n8n — https://github.com/n8n-io/n8n | Workflow execution and integration engine | Preferred candidate; inspect Sustainable Use License and enterprise terms before deployment |
| Node-RED — https://github.com/node-red/node-red | Alternative flow-based automation | Alternative candidate; Apache-2.0 |
| Activepieces — https://github.com/activepieces/activepieces | Alternative integration automation platform | Alternative candidate; inspect current license and edition terms |
| MCP specification — https://github.com/modelcontextprotocol/modelcontextprotocol | Tool/context interoperability protocol | RESEARCHED standard; not a complete agent dispatch protocol |
| OpenTelemetry — https://github.com/open-telemetry/opentelemetry | Traces, metrics, and logs | RECOMMENDED standard |

## 14.5 Authentication and security

| Resource | Use | Status |
|---|---|---|
| Auth.js — https://github.com/nextauthjs/next-auth | Authentication option for supported web stacks | Candidate; check current framework support |
| Keycloak — https://github.com/keycloak/keycloak | Self-hosted identity and access management | Later-stage candidate; potentially excessive for one Founder |
| OWASP ASVS — https://owasp.org/www-project-application-security-verification-standard/ | Application security verification checklist | RECOMMENDED standard |
| OWASP API Security Top 10 — https://owasp.org/www-project-api-security/ | API security threat review | RECOMMENDED standard |

## 14.6 Search and knowledge

| Resource | Use | Status |
|---|---|---|
| Meilisearch — https://github.com/meilisearch/meilisearch | Full-text search | Candidate |
| Typesense — https://github.com/typesense/typesense | Fast full-text search | Candidate |
| Qdrant — https://github.com/qdrant/qdrant | Optional vector retrieval | DEFERRED until semantic search needs are measured |
| pgvector — https://github.com/pgvector/pgvector | PostgreSQL vector extension | Not a direct MariaDB fit; alternative architecture only |

Start with relational filters and full-text search where sufficient. Do not add a vector database before there is a measured retrieval problem.

## 14.7 Standards and documentation

- Agent Skills specification: https://agentskills.io/specification
- Codex skills: https://developers.openai.com/codex/skills/
- GitHub Copilot agent skills: https://docs.github.com/en/copilot/concepts/agents/about-agent-skills
- GitHub webhooks: https://docs.github.com/en/webhooks
- GitHub REST API: https://docs.github.com/en/rest
- Google APIs: https://developers.google.com/apis-explorer
- Meta developer documentation: https://developers.facebook.com/docs/
- LinkedIn developer documentation: https://learn.microsoft.com/en-us/linkedin/
- TikTok developer documentation: https://developers.tiktok.com/
- n8n documentation: https://docs.n8n.io/

## 14.8 License and maintenance checks

Before adopting a resource:
1. Inspect LICENSE at the exact selected release/tag.
2. Check whether hosted/commercial use has additional terms.
3. Identify optional enterprise-only features.
4. Review security advisories and release cadence.
5. Check dependency footprint and deployment requirements.
6. Record the selected version and reason.
7. Add an upgrade and replacement strategy.

The table is a research shortlist, not legal advice or proof that every listed resource remains actively maintained. Recheck at adoption time.

## 14.9 Related chapters

- Chapter 02 — UI
- Chapter 03 — Architecture
- Chapter 05 — Backend
- Chapter 07 — Workflow Studio
- Chapter 13 — Delivery roadmap

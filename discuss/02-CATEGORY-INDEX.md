# Category Index — Where Every Detail Lives

This is the book’s subject index. Use it when you know the topic but do not know which chapter contains the full explanation.

| Category | What belongs here | Main chapter | Related chapters |
|---|---|---|---|
| Product purpose | Vision, outcomes, Founder role, scope, non-goals | 01 | 02, 03, 16 |
| Users and roles | Founder, Manager, developer agent, reviewer, automation identity | 01, 06 | 04, 09 |
| Web and mobile UI | Navigation, dashboard, screens, responsive layout, native-app decision | 02 | 12, 13 |
| UI behavior | Inbox, approvals, filters, command palette, status views, empty/error/loading states | 02 | 12 |
| UI-first development | Mock data, mock adapters, screen acceptance, replacement by real APIs | 02, 13 | 05, 12 |
| Backend modules and API contracts | Domain services, REST/OpenAPI, event envelope, errors, outbox, retries | 05 | 03, 04, 06, 12 |
| Data ownership and schema | Central entities, project-local state, authority matrix, projections, retention | 04 | 03, 05, 09 |
| Workflow lifecycle | Draft, validate, approve, publish, enable, run, retry, disable | 07 | 05, 09, 11 |
| Approval policy | Routine/coordinated/high risk, exact action binding, audit and expiry | 09 | 05, 06, 07 |
| Agent host adapters | CLI, MCP, webhooks, IDE extensions, manual fallback, capability matrix | 03, 06 | 05, 08 |
| Knowledge retrieval | Source registration, freshness, permissions, evidence citations, indexing | 10 | 04, 08, 09 |
| System architecture | Control plane, project plane, integration adapters, event flow, modular backend | 03 | 04, 05, 07 |
| Central database | Global project registry, agent registry, approvals, integrations, event ledger | 04 | 03, 05, 09 |
| Project databases | Project-owned management records, app data, local PM tools, sync boundaries | 04 | 03, 06 |
| Google Sheets and Drive | Reports, exports, knowledge files, external sync | 08, 10 | 04, 07 |
| Agent identity | Stable IDs, agent profiles, capabilities, sessions, project membership | 06 | 04, 09 |
| Agent ownership | Allowed paths, write scopes, shared-file ownership, cross-agent boundaries | 06, 09 | 04, 05 |
| Manager M | Planning, inbox, dependency checks, review, Agent Dispatch | 06 | 02, 05, 10 |
| Agent communication | Guest rooms, messages, acknowledgements, handoffs, blockers | 06 | 04, 05 |
| Status automation | Agent status update, event trigger, Manager refresh, Founder notification | 05, 06 | 07, 09 |
| Approvals | Founder approval queue, Manager approval authority, approval evidence | 09 | 02, 05, 06 |
| n8n | Workflow engine, webhook triggers, GET/POST actions, execution history | 07 | 05, 08, 11 |
| Workflow builder UI | Workflow catalogue, visual canvas, configuration forms, run history | 02, 07 | 11, 14 |
| Webhooks | Endpoint registry, signatures, idempotency, retries, event validation | 05, 07, 09 | 08 |
| JSON import/export | Versioned manifests, schemas, preview, validation, secrets exclusion, rollback | 11 | 05, 07, 08 |
| GitHub | Repositories, branches, commits, PRs, issues, workflow runs, agent evidence | 08 | 06, 10 |
| Social platforms | LinkedIn, Facebook, Instagram, TikTok; post ideas and publishing status | 08 | 07, 09, 10 |
| Hosting and domains | Provider inventory, project environment, deployment visibility, DNS records | 08, 15 | 03, 09 |
| Zara Assistant | Natural-language queries, action previews, approvals, tool routing | 10 | 02, 05, 09 |
| Knowledge base | Project docs, decisions, Markdown, search, source citations | 10 | 04, 08 |
| Daily briefing | Daily summaries, pending approvals, blockers, project changes | 10 | 04, 08 |
| Security | Authentication, authorization, secrets, tokens, audit, privacy | 09 | 03, 04, 05, 08 |
| Deployment | Environments, backups, monitoring, recovery, release approvals | 15 | 03, 09, 13 |
| Open-source resources | Libraries, protocols, automation engines, licenses, adoption status | 14 | 02, 03, 05, 07 |
| Delivery phases | UI-first sequence, acceptance criteria, dependencies, deferred work | 13 | All |
| Historical context | Earlier Zara My Digi try-on concept and current product distinction | 16 | 01 |

## Category expansion rule

When a category grows, expand its existing chapter or add a clearly numbered subchapter. Do not create multiple competing sources for the same decision.

Every new chapter must:
1. State its purpose and scope.
2. Identify confirmed requirements separately from proposals.
3. Link related chapters.
4. Define UI implications where relevant.
5. Define data/API/event implications where relevant.
6. List permissions and approval needs.
7. Identify dependencies, risks, and open decisions.
8. Record relevant open-source resources and their license status.
9. Define acceptance evidence if the topic is implementable.

## Source-of-truth rule

The blueprint describes intended product behavior. The approved architecture decision records describe chosen technical direction. The implementation repository, migrations, tests, and runtime evidence describe what has actually been built. Never treat a proposed chapter as proof that a feature already exists.

## Phase 1 handoff navigation

- [Chapter 02A — Report-based UI review](chapters/02a-phase-1-ui-handoff-review.md): implementation claims, evidence gaps, acceptance checks and Agent Dispatch.
- [Chapter 02, section 2.12](chapters/02-ui-and-product-experience.md#212-phase-1-reported-implementation-12-december-2026): reported UI decisions.
- [Chapter 12, section 12.10](chapters/12-ui-to-backend-integration-map.md#1210-reported-frontend-integration-baseline-12-december-2026): provisional route/service mapping.
- [Chapter 13, section 13.14](chapters/13-ui-first-delivery-roadmap.md#1314-current-delivery-checkpoint-12-december-2026): current milestone status.

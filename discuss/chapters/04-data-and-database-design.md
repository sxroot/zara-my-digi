# Chapter 04 — Data and Database Design

## 4.1 Database objective

MariaDB is the current preferred direction for Zara My Digi's central relational data. The design must support one Founder today, multiple projects, many agents, event history, approvals, integrations, and future extension without turning the platform into a public multi-tenant SaaS prematurely.

The database design must distinguish the control plane from each project's application and management data.

## 4.2 Two data ownership layers

### A. Zara Core Database

The central database is authoritative for global platform records:
- Founder account and preferences.
- Project registry and project connector metadata.
- Global agent and Manager registry.
- Project membership and identity mapping.
- Integration/provider registry and credential references.
- Global approval records and approval policies.
- Automation catalogue and workflow metadata.
- Received event ledger and cross-project projections.
- Global notifications and briefing metadata.
- Knowledge source registry and sync cursors.
- Audit and platform security events.

### B. Project Management Database

Each project may maintain its own management database or an approved local management store. It is authoritative for project-local:
- Phases and tasks.
- Agent assignments and local ownership.
- Dependencies and readiness.
- Messages and guest rooms.
- Handoffs and blockers.
- Validation runs and project evidence.
- Project decisions and project activity.
- Project-specific status and local Manager state.

The project application database remains separate from its management database where that distinction exists. Zara My Digi should not become the owner of the project's business records, customer orders, product inventory, or other application data merely because it monitors the project.

## 4.3 Authority matrix

| Data | Authoritative owner | Zara behavior |
|---|---|---|
| Founder identity and preferences | Zara Core | Read/write under Founder session |
| Project registry | Zara Core | Authoritative |
| Project application records | Project application DB | No direct mutation by default |
| Project task/agent state | Project management DB | Read through connector; write only approved APIs |
| Global approvals | Zara Core | Authoritative approval ledger |
| Project decision details | Project management DB | Sync reference and summary |
| Git code and commits | Git provider/repository | Read provider evidence; writes through approved Git operations |
| Workflow execution history | Selected execution engine | Store run references and status projections |
| External social content | Social provider | Read/write only through granted provider scopes |
| Daily summaries | Zara Core, with source links | Store generated summary and evidence references |
| Credentials | Secret store or encrypted secret service | Store reference and metadata, not plaintext in normal tables |

## 4.4 Suggested central entities

The names below are logical model concepts, not a final SQL schema.

### Identity and projects
- users
- user_sessions
- projects
- project_environments
- project_connectors
- project_source_registry
- project_memberships

### Agents and governance
- agents
- agent_hosts
- agent_capabilities
- agent_sessions
- agent_project_memberships
- agent_permission_policies
- agent_tokens or token references
- managers
- manager_project_memberships

### Work and communication
- phases
- tasks
- task_dependencies
- task_events
- messages
- message_rooms
- message_recipients
- handoffs
- artifacts
- validation_runs
- decisions
- approvals
- approval_events

### Integrations and automation
- providers
- integration_connections
- integration_scopes
- credential_references
- webhook_endpoints
- webhook_deliveries
- automation_definitions
- automation_versions
- automation_runs
- automation_run_events
- provider_sync_cursors

### Intelligence and operations
- event_inbox
- event_outbox
- notifications
- knowledge_sources
- knowledge_documents
- knowledge_chunks or indexed references
- daily_briefings
- audit_log
- system_health_snapshots
- import_export_jobs

## 4.5 Required common fields

Where appropriate, records should include:
- Stable primary ID.
- Project ID and owner/agent ID where relevant.
- Created and updated timestamps in UTC.
- Actor identity and actor type.
- Status and status version.
- Source system and source record ID.
- Correlation ID and causation ID for event-driven actions.
- Soft-delete or archival state only where the domain requires it.
- Optimistic version or revision for concurrency-sensitive updates.

Use explicit foreign keys and indexes for project, owner, status, timestamps, and external source identifiers. Keep event and audit history append-oriented.

## 4.6 Project-local agent write model

A developer agent must not receive broad database credentials. It should submit a structured update through a project-local API, CLI, or agent bridge.

The backend verifies:
1. The agent identity is valid.
2. The agent belongs to the target project.
3. The task is assigned to that agent or the agent has an explicit permission.
4. The requested field transition is allowed.
5. The update does not cross an ownership boundary.
6. Evidence is attached when the transition requires it.

The project system commits the update and records the event. Zara receives the event through the connector.

## 4.7 Cross-project projections

Zara Core should keep a read model for cross-project overview, not a second uncontrolled writable copy of every project record.

Example projection fields:
- Project ID and name.
- Agent ID and display name.
- Current task reference.
- Project-reported state.
- Last event time.
- Last successful reconciliation time.
- Source system.
- Freshness: LIVE, RECENT, STALE, UNKNOWN.
- Connector health.

The projection is refreshed by events and periodic reconciliation. The project database remains authoritative for project-local work.

## 4.8 Google Sheets and Drive

Google Sheets is a reporting and optional operational mirror, not the primary database for permissions, task state, or approvals.

Google Drive stores approved documents, exports, reports, and other files. The database should store Drive file IDs, URLs, metadata, ownership, and access status rather than duplicating all file bytes.

A failed Sheets update must not roll back a valid project task update. Sync failures are recorded and retried independently.

## 4.9 Data integrity and concurrency

- Use transactions for related state and event writes.
- Use an outbox pattern to avoid losing an event after a successful database commit.
- Use idempotency keys for retried updates.
- Use optimistic locking or version checks for concurrent edits.
- Enforce unique external IDs within the relevant provider/project scope.
- Prevent duplicate task transitions and duplicate approval execution.
- Avoid shared network-mounted SQLite files for concurrent agents.
- Use project-local database adapters when projects have independent environments.

## 4.10 Data retention and privacy

Define retention periods for event payloads, logs, briefings, attachments, and tokens. Store the minimum external data required for the product purpose. Redact secrets and private customer information from logs and AI context. Allow archival and export of user-owned project records.

## 4.11 Migration policy

No existing project database should be migrated into Zara Core as part of the UI-first phase. First inventory schemas, ownership, current state, and connector capabilities. Migration or synchronization requires a separate approved plan with backup, dry-run, reconciliation, and rollback.

## 4.12 Open database decisions

- Exact MariaDB version and hosting.
- Whether each project has a local PM database, a schema in a shared DB, or a file-based adapter.
- Which projects expose a safe API versus direct read-only database connector.
- Whether the first release uses a dedicated secret manager or encrypted environment-based secrets.
- Retention periods and backup schedule.

## 4.13 Related chapters

- Chapter 03 — System architecture
- Chapter 05 — Backend, APIs, and event contracts
- Chapter 06 — Agent governance and LMADF
- Chapter 09 — Security, permissions, and approvals

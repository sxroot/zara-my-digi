# Chapter 05 — Backend, APIs, and Event Contracts

## 5.1 Backend objective

Provide a stable, secure application API between the UI, Zara Core database, project connectors, agent adapters, automation engine, and external providers.

The backend is the policy enforcement point. Clients, agents, and n8n must not bypass its authorization rules for protected operations.

## 5.2 Proposed backend modules

| Module | Responsibility |
|---|---|
| Identity | Founder authentication, sessions, device/session controls |
| Authorization | Project membership, role and resource permissions |
| Projects | Registry, environments, repositories, connector health |
| Agents | Identity, host type, capabilities, sessions, membership |
| Work management | Phases, tasks, dependencies, status transitions |
| Messaging | Inbox, guest rooms, acknowledgements, handoffs |
| Manager orchestration | Event interpretation, plan proposals, dispatch records |
| Approvals | Approval requests, decisions, evidence, execution gates |
| Integrations | Provider connections, scopes, sync and health |
| Webhooks | Endpoint registry, signature checks, idempotency, delivery logs |
| Workflows | Definitions, versions, engine adapter, run history |
| Knowledge | Sources, documents, indexing, retrieval references |
| Briefings | Daily/weekly summary assembly and export |
| Configuration | Versioned settings, import/export, schema validation |
| Audit | Security and business-action history |

## 5.3 API design principles

- Use a versioned REST API for core resource operations.
- Publish an OpenAPI description for human and machine discovery.
- Use typed schemas for request and response validation.
- Use AsyncAPI or equivalent documentation for event channels and asynchronous contracts.
- Use consistent pagination, filtering, sorting, and error formats.
- Use idempotency keys for create/execute/approve operations that may be retried.
- Return stable resource IDs and source references.
- Enforce project and agent permissions on every write.
- Keep provider-specific API details inside adapters.
- Never expose raw database credentials to the UI or developer agents.

## 5.4 Candidate resource groups

The following are logical route groups, not final route commitments:

- /api/v1/projects
- /api/v1/projects/{projectId}/agents
- /api/v1/agents/{agentId}/status
- /api/v1/tasks and /api/v1/tasks/{taskId}
- /api/v1/tasks/{taskId}/events
- /api/v1/messages and /api/v1/rooms
- /api/v1/handoffs
- /api/v1/approvals
- /api/v1/integrations
- /api/v1/webhooks
- /api/v1/workflows
- /api/v1/workflows/{workflowId}/runs
- /api/v1/knowledge/search
- /api/v1/briefings
- /api/v1/config/import
- /api/v1/config/export
- /api/v1/events/ingest

Final routes must be designed from UI needs and source-system capabilities, then documented in OpenAPI.

## 5.5 Event envelope

Every inbound event should use a common envelope containing:
- event_id — globally unique event identifier.
- event_type — stable, versioned event name.
- schema_version — payload contract version.
- occurred_at — source event time in UTC.
- received_at — Zara receipt time in UTC.
- source_system — project adapter, agent bridge, GitHub, n8n, or provider.
- source_actor — user, agent, Manager, or service identity.
- project_id — project scope when applicable.
- entity_type and entity_id — changed resource.
- correlation_id — workflow or request correlation.
- causation_id — event/action that caused this event.
- idempotency_key — deduplication identity.
- payload — validated event-specific fields.
- evidence_refs — links to commits, files, logs, or records.

The event envelope is a proposed contract. It must be versioned before production use.

## 5.6 Initial event catalogue

- agent.status_changed
- agent.heartbeat_received
- task.created
- task.assigned
- task.progress_updated
- task.blocked
- task.completed
- task.needs_verification
- task.verified
- task.accepted
- dependency.ready
- dependency.blocked
- message.created
- message.acknowledged
- handoff.created
- approval.requested
- approval.decided
- workflow.published
- workflow.run_started
- workflow.run_completed
- workflow.run_failed
- integration.health_changed
- provider.sync_completed
- briefing.generated

Events should describe facts that occurred. Proposed actions are stored as proposals until approved and executed.

## 5.7 Agent status update flow

1. Agent sends a status update through its authorized project interface.
2. Backend checks agent identity, assignment, project membership, ownership, and allowed transition.
3. Backend writes the status and an event atomically or through an outbox.
4. Connector forwards the event to Zara Core.
5. Zara Core validates and stores the event idempotently.
6. Manager inbox receives a notification.
7. Manager fetches current task, dependency, ownership, and evidence records.
8. Manager decides whether to acknowledge, request clarification, review, or prepare a proposed next action.
9. Founder is notified if the next action requires approval.

A status update does not automatically authorize the Manager to reassign work outside approved scope.

## 5.8 Webhook intake and delivery

For every webhook:
- Require HTTPS in deployed environments.
- Verify an HMAC or provider signature where supported.
- Validate timestamp and replay window.
- Validate event type, source, and schema.
- Use provider delivery ID or idempotency key to deduplicate.
- Persist the delivery result before acknowledging when possible.
- Return quickly and process heavier work asynchronously.
- Retry transient failures with bounded backoff.
- Preserve a failed-delivery record for manual replay.
- Do not trust the payload to choose arbitrary project IDs or permissions.

GitHub's official webhook guidance recommends using secrets, HTTPS, checking event type, using delivery IDs, and redelivering missed deliveries. See the resource links in Chapter 14.

## 5.9 Real-time delivery

The backend can publish authorized UI updates through SSE or WebSockets. The event store remains durable. If a client disconnects, it should reconnect and fetch changes since its last cursor rather than assume no events occurred.

## 5.10 Manager orchestration boundary

The Manager may:
- Read project events and authoritative project state.
- Identify blockers and dependency changes.
- Draft a phase, task, or prompt.
- Request a review or approval.
- Dispatch an approved assignment through a supported adapter.

The Manager may not:
- Invent a successful agent dispatch.
- Treat a message as a task assignment.
- Modify another agent's owned data without explicit authority.
- execute production, destructive, or sensitive actions without the required approval.
- Treat a stale event payload as the current project state.

## 5.11 Error handling

Use consistent categories: VALIDATION_ERROR, UNAUTHENTICATED, FORBIDDEN, NOT_FOUND, CONFLICT, RATE_LIMITED, PROVIDER_UNAVAILABLE, STALE_VERSION, DUPLICATE_EVENT, APPROVAL_REQUIRED, and INTERNAL_ERROR.

Return a trace/correlation ID for support. Do not expose stack traces, secrets, or private payloads to the UI.

## 5.12 Related chapters

- Chapter 04 — Data and database design
- Chapter 06 — Agent governance and LMADF
- Chapter 07 — Automation and Workflow Studio
- Chapter 09 — Security and approvals
- Chapter 12 — UI-to-backend integration map

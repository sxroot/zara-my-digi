# Chapter 09 — Security, Permissions, and Approvals

## 9.1 Security objective

Zara My Digi centralizes access to sensitive project, agent, repository, cloud, and social accounts. A mistake in the control plane could affect many projects. Security must therefore be enforced in the backend and integration runtime, not just in UI prompts.

## 9.2 Identity and authentication

Proposed initial model:
- One Founder account.
- Strong authentication and secure session handling.
- Optional passkey/MFA.
- Session expiry, revocation, and device visibility.
- No public signup in the initial personal release.
- Separate service identities for connectors, agents, and automation workers.

## 9.3 Authorization

Use deny-by-default authorization with resource and project scope. Consider RBAC for role-level capabilities and ABAC/policy checks for project membership, task ownership, risk level, environment, and action type.

Example permission dimensions:
- Actor type: Founder, Manager, developer agent, reviewer, automation, connector.
- Project membership.
- Resource ownership.
- Allowed action.
- Environment: local, development, staging, production.
- Risk class.
- Approval requirement.
- Time-limited grant or session.

An agent's prompt instructions are not a security boundary. Backend authorization and scoped credentials are required.

## 9.4 Agent least privilege

- Do not provide agents direct unrestricted central DB credentials.
- Prefer a project-local API or bridge.
- Give each agent a scoped identity and short-lived token where practical.
- Restrict writes to owned tasks and allowed fields/paths.
- Separate read access from write access.
- Revoke access when membership or assignment ends.
- Log rejected cross-scope attempts.
- Protect shared files and contracts with explicit ownership.

## 9.5 Approval policy

### Routine
Reversible local actions within an approved task may proceed within the granted scope.

### Coordinated
Shared contract changes, cross-module work, new integrations, schema changes, or reassignment require Manager coordination. Material scope or architecture changes require Founder approval.

### High risk
Production deployment, destructive/irreversible data changes, security/authentication changes, credential changes, payment behavior, external publishing, and infrastructure modifications require explicit Founder approval and a recovery plan.

Approval must be bound to a specific action, target, version, and scope. A general “yes” must not authorize unrelated future operations.

## 9.6 Approval record

Store:
- Approval ID.
- Requesting actor and actor type.
- Proposed action and exact parameters or immutable payload hash.
- Project, target resource, and environment.
- Risk class.
- Evidence and expected impact.
- Decision: APPROVED, REJECTED, CHANGES_REQUESTED, EXPIRED, or CANCELLED.
- Founder identity and decision time.
- Expiry and one-time execution state.
- Resulting execution ID and audit reference.

## 9.7 Secret handling

- Do not put secrets in prompts, Markdown, Git commits, logs, screenshots, JSON exports, or ordinary database columns.
- Use encrypted storage or a dedicated secret manager.
- Store secret references in workflow manifests.
- Mask secrets in UI.
- Rotate/revoke tokens when exposed or no longer needed.
- Restrict outbound HTTP destinations to reduce SSRF and data-exfiltration risks.

## 9.8 Audit and traceability

Audit important events: login/session changes, permission grants, agent writes, approval decisions, workflow publication, provider actions, exports, imports, and security failures. Include actor, time, target, action, correlation ID, result, and evidence reference. Avoid recording raw sensitive payloads.

## 9.9 Import/export security

Validate JSON against versioned schemas. Reject unknown privileged fields, embedded credentials, unsafe workflow URLs, and unauthorized project references. Preview changes before apply. Require approval for changes that create credentials, grant permissions, publish workflows, or affect production.

## 9.10 Backup and incident response

Back up databases and configuration, test restore, and keep a documented process for revoking tokens, disabling webhooks, suspending agent identities, and recovering the platform. A backup that has never been restored is not verified.

## 9.11 Related chapters

- Chapter 04 — Database design
- Chapter 05 — Backend and event contracts
- Chapter 07 — Workflow Studio
- Chapter 08 — Integrations
- Chapter 15 — Operations and recovery

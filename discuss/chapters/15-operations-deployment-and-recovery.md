# Chapter 15 — Operations, Deployment, and Recovery

## 15.1 Purpose

Zara My Digi is a private control platform. Its deployment must protect central credentials and provide reliable recovery because it may coordinate multiple projects and automation accounts.

## 15.2 Environment separation

Maintain separate local/development, staging, and production environments. Each environment has distinct database, webhook endpoints, OAuth apps/redirects where required, and secrets. Do not reuse production credentials in local tests.

## 15.3 Deployment shape

The initial deployment may include:
- Web frontend.
- Backend API.
- Background worker for events, retries, sync, and briefings.
- MariaDB.
- n8n as a separate service or external installation.
- Object/file storage for approved artifacts where needed.
- Reverse proxy and HTTPS.
- Monitoring and backup jobs.

Exact host/domain/provider choices remain OPEN. Do not assume that all current personal hosting accounts are suitable for long-running workers or sensitive production services.

## 15.4 Configuration and secrets

Use environment-specific configuration and a secret manager or encrypted secret storage. Never commit .env files, tokens, database passwords, private keys, or production dumps. Use separate service accounts and minimum required permissions.

## 15.5 Health and observability

Monitor:
- API availability and latency.
- Database connectivity and backup age.
- Event intake rate and queue age.
- Outbox delivery and retry counts.
- Webhook signature failures and duplicates.
- Project connector freshness.
- n8n connection and workflow failures.
- Provider rate limits and token expiry.
- Agent bridge availability where observable.
- Failed login and authorization events.

Use correlation IDs across event, Manager, agent, workflow, and provider operations.

## 15.6 Backup strategy

Back up MariaDB using a consistent method and protect backup files. Include:
- Database backup.
- Application configuration without exposing secrets.
- Workflow/configuration exports.
- Knowledge metadata and approved documents.
- Recovery instructions.
- Encryption and access controls.

Set retention and off-site copy rules after hosting and data volume are known.

## 15.7 Restore verification

A backup is only useful if it can be restored. Periodically:
1. Restore into an isolated environment.
2. Validate schema and record counts.
3. Verify application startup and authentication.
4. Check connector references and event history.
5. Verify n8n/workflow references.
6. Document missing external secrets and reauthorization steps.

## 15.8 Incident response

Prepare procedures to:
- Revoke a compromised Founder session or integration token.
- Disable a malicious or misconfigured webhook.
- Pause automation workflows.
- Suspend an agent identity.
- Stop outbound provider actions.
- Preserve audit evidence.
- Restore from a known-good backup.
- Reconcile project state after recovery.

## 15.9 Release process

A production release requires:
- Approved scope and exact commit.
- Tests and security checks.
- Staging validation.
- Backup and restore plan.
- Migration plan if schema changes.
- Rollback trigger and owner.
- Explicit Founder approval.
- Post-release smoke tests and monitoring.

## 15.10 Cost and operational complexity

Prefer a small number of dependable services. Avoid adding separate databases, search engines, message brokers, or orchestration clusters until real load or reliability needs justify them. Track provider API limits and hosting costs before enabling recurring automations.

## 15.11 Related chapters

- Chapter 03 — Architecture
- Chapter 04 — Data and database design
- Chapter 09 — Security and approvals
- Chapter 13 — Delivery roadmap

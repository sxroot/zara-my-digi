# Chapter 07 — Automation and Workflow Studio

## 7.1 Purpose

Workflow Studio is the Founder-facing control surface for creating, configuring, testing, publishing, and monitoring automations. n8n is the preferred initial execution engine because it already provides workflow execution, nodes, credentials, triggers, and execution history.

Zara My Digi should not rebuild n8n's execution engine. It should provide an integrated catalogue, safer configuration experience, project-aware context, approvals, and visibility across workflows.

## 7.2 Responsibilities

Zara My Digi owns:
- Workflow catalogue and metadata.
- Project association and ownership.
- Trigger/action configuration metadata.
- Approval and publication state.
- Version references and import/export manifests.
- Execution summaries and correlation with project events.
- User-facing run history and error explanations.

n8n owns:
- Workflow graph execution.
- Node runtime.
- Credential use inside its own credential store.
- Scheduling and supported triggers.
- Node-level execution data and logs.

## 7.3 UI capabilities

- Workflow list with project, category, tags, enabled state, owner, and last run.
- Workflow detail with purpose, trigger, inputs, outputs, dependencies, and version.
- Visual node canvas or configuration editor.
- HTTP webhook configuration for GET/POST where appropriate.
- Request header/query/body configuration with secret references.
- Payload schema and sample data.
- Test/dry-run experience.
- Approval and publish controls.
- Execution history with duration, status, retries, and failure reason.
- Enable, pause, disable, duplicate, and archive operations with clear confirmation.
- Import/export of safe configuration.

## 7.4 Workflow lifecycle

DRAFT → VALIDATING → NEEDS_APPROVAL (where required) → PUBLISHED → ENABLED → RUNNING → SUCCEEDED / FAILED / CANCELLED.

A workflow definition may be valid but not enabled. A successful test is not proof that the production workflow is safely configured. Publication and activation are separate actions.

## 7.5 Trigger and action types

Possible categories:
- Webhook received.
- Schedule/cron.
- GitHub repository event.
- Agent status changed.
- Task completed or blocked.
- Approval decided.
- Google Drive file created or updated.
- Google Sheets row or report updated.
- Social post idea or publishing event.
- Manual Founder action.
- HTTP request to an approved service.

The exact trigger set depends on the chosen engine and connected provider capabilities.

## 7.6 GET and POST integration configuration

A reusable HTTP action may include:
- Method.
- Approved HTTPS endpoint.
- Query parameters.
- Headers with credential references.
- JSON body template.
- Input and output schema.
- Timeout.
- Retry policy.
- Idempotency behavior.
- Allowed destination/host policy.
- Response mapping.

Do not allow arbitrary internal-network requests, local metadata endpoints, credential leakage, or unrestricted server-side request forgery. Enforce outbound destination policy in the backend/worker, not only in the UI.

## 7.7 Safe workflow publishing

1. Create or import a draft.
2. Validate schema, node compatibility, credential references, and target project.
3. Show a readable diff from the currently published version.
4. Run a test using synthetic or approved data.
5. Identify external side effects and affected accounts.
6. Request Founder approval where required.
7. Publish and enable through the engine adapter.
8. Verify the engine response and record the exact version.
9. Monitor execution and failures.
10. Disable or roll back using an approved prior version if needed.

## 7.8 Failure handling

Display the run ID, workflow version, trigger, project, started/finished times, result, error category, retry count, and provider reference. Keep raw sensitive payloads out of ordinary UI and logs. Provide replay only when idempotency and side-effect safety are understood.

## 7.9 Future extensibility

A normalized workflow adapter may later support more than n8n, but a second engine should only be added when there is a clear use case. Avoid building a generic visual automation language before the n8n integration is proven.

## 7.10 Related chapters

- Chapter 05 — Backend and event contracts
- Chapter 08 — Integrations
- Chapter 09 — Security and approvals
- Chapter 11 — JSON configuration and import/export
- Chapter 14 — Open-source resources

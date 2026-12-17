# Table of Contents

Return to the [Book Cover](00-BOOK-COVER.md) or use the [Category Index](02-CATEGORY-INDEX.md) to locate a specific detail.

## Part I — Product foundation

| Chapter | Document | Main question |
|---|---|---|
| 01 | [Product vision and scope](chapters/01-product-vision-and-scope.md) | What is Zara My Digi, who uses it, and what does it own? |
| 02 | [UI and product experience](chapters/02-ui-and-product-experience.md) | What screens, navigation, interactions, and responsive behavior must exist? |
| 03 | [System architecture](chapters/03-system-architecture.md) | How do clients, backend, project systems, agents, events, and automation connect? |

## Part II — Engineering foundation

| Chapter | Document | Main question |
|---|---|---|
| 04 | [Data and database design](chapters/04-data-and-database-design.md) | What data is central, what stays in each project, and who owns it? |
| 05 | [Backend, APIs, and event contracts](chapters/05-backend-apis-and-event-contracts.md) | How do services communicate and preserve reliable state? |
| 06 | [Agent governance and LMADF](chapters/06-agent-governance-and-lmadf.md) | How do agents, Managers, assignments, guest rooms, and verification work? |
| 07 | [Automation and Workflow Studio](chapters/07-automation-and-workflow-studio.md) | How does the UI configure and operate n8n and other workflow engines? |
| 08 | [Integrations and connectors](chapters/08-integrations-and-connectors.md) | How do GitHub, Google, social platforms, hosting, and other tools connect? |
| 09 | [Security, permissions, and approvals](chapters/09-security-permissions-and-approvals.md) | How are accounts, secrets, agent scopes, approvals, and audit protected? |

## Part III — Intelligence and extensibility

| Chapter | Document | Main question |
|---|---|---|
| 10 | [Zara Assistant, knowledge, and reporting](chapters/10-assistant-knowledge-and-reporting.md) | How does Zara answer from connected evidence and prepare useful briefings? |
| 11 | [JSON configuration and import/export](chapters/11-json-configuration-and-import-export.md) | How can sections, integrations, workflows, and settings be changed safely? |
| 12 | [UI-to-backend integration map](chapters/12-ui-to-backend-integration-map.md) | Which UI sections need which data, API operations, events, and permissions? |

## Part IV — Delivery and operations

| Chapter | Document | Main question |
|---|---|---|
| 13 | [UI-first delivery roadmap](chapters/13-ui-first-delivery-roadmap.md) | What should be built first, and what proves each phase is complete? |
| 14 | [Open-source resource register](chapters/14-open-source-resource-register.md) | Which reusable projects and standards are relevant, and what are their license limits? |
| 15 | [Operations, deployment, and recovery](chapters/15-operations-deployment-and-recovery.md) | How will the private platform run, be monitored, backed up, and restored? |
| 16 | [Decisions, risks, and historical context](chapters/16-decisions-risks-and-historical-context.md) | What is confirmed, what is open, and what must not be confused? |

## Reading paths

### For a new AI Manager
Read chapters 01, 03, 04, 05, 06, 09, 11, 12, and 13 first. Then inspect the Agent XYZ / LMADF 2.0 skill.

### For a UI agent
Read chapters 01, 02, 03, 12, and 13. Implement only the approved UI phase and use the UI-to-backend map to avoid hard-coding future service assumptions.

### For a backend or database agent
Read chapters 03, 04, 05, 06, 09, 11, and 12. Do not start production integrations or migrations without explicit approval.

### For an automation/integration agent
Read chapters 05, 07, 08, 09, 10, and 11. Check each provider's actual API permissions and license before implementation.

### For the Founder
Start with chapters 01, 02, 03, 13, 14, and 16. The decision register identifies where Founder input is required.

## Related external project

- [Agent XYZ — public LMADF framework](https://github.com/sxroot/agentxyz)
- [LMADF 2.0 skill](https://github.com/sxroot/agentxyz/blob/main/lmadf/SKILL.md)

The framework is a governance reference. Zara My Digi is a separate private product that may implement compatible workflows and interfaces.

## Delivery evidence and review records

- [Chapter 02A — Phase 1 third-party UI handoff assessment](chapters/02a-phase-1-ui-handoff-review.md): reported implementation, contract review, limitations, verification gate and Agent Dispatch.

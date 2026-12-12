# Chapter 10 — Zara Assistant, Knowledge, and Reporting

## 10.1 Purpose

Zara is the conversational interface to the platform's authorized project and integration data. It should answer questions, prepare summaries, identify blockers, and propose actions with source evidence.

Zara My Digi stores durable project state and knowledge references. The assistant model is replaceable and must not become the only place where project history exists.

## 10.2 Example questions

- Which project has an agent blocked or waiting for verification?
- Is any Manager waiting for a Founder decision?
- What changed in Gazi Electronics since yesterday?
- Which GitHub PRs have unresolved review comments?
- What did the Your Choice agents finish this week?
- Is a workflow failing or a connector requiring reauthorization?
- Find the latest LinkedIn post idea and its design prompt.
- Show the last weekly summary saved to Drive.
- Which agent is idle, and how do we know its presence is current?

## 10.3 Evidence-first answers

For each important factual answer, Zara should identify:
- Source system or document.
- Project and record identifier.
- Last-updated timestamp.
- Freshness state.
- Whether the answer is directly observed, summarized, inferred, or proposed.

If evidence is missing or stale, say so. Do not invent agent activity or treat absence of events as proof of inactivity.

## 10.4 Knowledge sources

Potential sources:
- Project README and documentation.
- LMADF skill and project-specific instructions.
- GitHub issues, PRs, commits, and release notes.
- Project management records and guest-room messages.
- Approved Google Drive files and Sheets reports.
- Design briefs, post ideas, prompts, and asset references.
- Daily and weekly summaries.
- Integration and workflow documentation.

Use source permissions during retrieval. A document should not become globally searchable merely because one project connector can access it.

## 10.5 Knowledge processing

1. Register source and owner.
2. Fetch only through an authorized connector.
3. Store metadata, content reference, checksum, and sync cursor.
4. Extract or index content as permitted.
5. Preserve source link, timestamps, and access scope.
6. Refresh when source changes.
7. Remove or invalidate access when source permissions are revoked.

A vector index may help semantic retrieval, but relational records and source documents remain authoritative. Vector search is optional, not a requirement for the first UI.

## 10.6 Daily briefing

A daily summary may include:
- Completed and verified work.
- New tasks and assignments.
- Blockers and dependencies.
- Pending Founder approvals.
- Agent status and freshness.
- GitHub changes and review activity.
- Workflow failures and integration health.
- New content ideas and saved design prompts.
- Next recommended actions.

A briefing should separate facts from recommendations and link to evidence. The delivery schedule, timezone, and channels are configurable and must not be assumed.

## 10.7 Weekly and project reports

Allow reports by project, time window, agent, or category. Export to Google Drive or Sheets only after the destination and permissions are configured. Store the generated report reference and source range.

## 10.8 Assistant action policy

Zara may prepare drafts and action previews. For actions that require approval, it must wait for an explicit decision. It may report success only after the connected service confirms the action.

Read-only questions should not create unnecessary approval friction. Sensitive writes should have a clear confirmation summary.

## 10.9 Related chapters

- Chapter 04 — Database design
- Chapter 08 — Integrations
- Chapter 09 — Security and approvals
- Chapter 11 — JSON configuration and import/export

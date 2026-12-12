# Chapter 06 — Agent Governance and LMADF Integration

## 6.1 Governance objective

Zara My Digi should preserve the practical strengths of the Founder-led LMADF workflow while making status, messages, approvals, and assignments visible and exchangeable through structured project data.

The current governance reference is the public Agent XYZ repository and its LMADF 2.0 skill:

- Repository: https://github.com/sxroot/agentxyz
- Skill: https://github.com/sxroot/agentxyz/blob/main/lmadf/SKILL.md

Zara My Digi does not replace LMADF. It provides a UI, persistent coordination layer, event transport, and integration adapters around compatible project workflows.

## 6.2 Roles

### Founder
- Owns product intent, priorities, requirements, material scope changes, sensitive approvals, and release approval.
- Can inspect all registered projects within the platform's authorized connections.
- Can approve, reject, defer, or request changes to Manager proposals.
- Remains the final authority for high-risk actions.

### Manager M
- Owns project planning, phase coordination, task assignments, dependencies, integration, independent verification, and status reporting.
- Reads structured events and then checks the authoritative project state.
- Prepares the next useful plan or prompt.
- Maintains Agent Dispatch with every active agent, including idle agents.
- Does not claim that a separate chat or agent was launched unless dispatch is confirmed.

### Developer agents
Examples include UI, backend/API, database, integrations, QA, security, and DevOps roles. The number and role names are project-dependent.

Each developer agent has:
- Stable agent_id.
- Project membership.
- Host/tool identity.
- Role and capability list.
- Allowed and forbidden write scopes.
- Current assignment and dependencies.
- Message and guest-room identity.
- Session/heartbeat state.
- Evidence and handoff requirements.

### Reviewer / QA
Reviews work independently from the implementation owner. Developer completion and technical verification remain separate states.

## 6.3 Stable identity model

Do not use a display name alone as identity. A project agent identity should include:
- Global agent record ID.
- Project-specific membership ID.
- Host/tool type.
- Human-readable label.
- Role.
- Runtime/session reference when available.
- Permission policy reference.
- Credential reference or authenticated connection identity.

One physical AI tool may run multiple project-specific agent identities, but their assignments and data scopes must remain separate.

## 6.4 Project ownership and write boundaries

Each agent can inspect the authorized project context needed for its task, but write access is scoped.

Examples:
- UI agent owns public frontend paths and UI-related contracts.
- Backend agent owns API and service paths.
- Database agent owns schema and migration files.
- Integration agent owns connector modules and webhook adapters.
- QA agent owns test plans and review evidence.

The exact paths and ownership must be set in each project's plan. These are examples, not universal fixed roles.

A guest-room message does not grant permission to edit the recipient's files. Cross-scope improvements are reported to the Manager.

## 6.5 Project-local state

The project remains the authoritative source for its tasks, dependencies, agent assignments, messages, handoffs, and validation records. The project may implement this using MariaDB, SQLite, another database, or a validated file-based store according to its own workflow.

Zara Core receives events and maintains cross-project visibility. It does not overwrite project-local state merely to make a dashboard look consistent.

## 6.6 Guest rooms and Manager inbox

Use a structured message model:
- Stable message ID.
- Sender and recipient agent IDs.
- Project, phase, task, and contract references.
- Message type: information, dependency, defect, decision request, handoff.
- Concise body and evidence references.
- Created and acknowledged timestamps.
- Resolution state.

A recipient-specific guest room can remain a readable Markdown/file view where useful. The database stores message metadata, state, and path/reference. The same message should not be duplicated across many files and databases without a canonical ID.

## 6.7 Status lifecycle

Suggested lifecycle:
- PENDING
- READY
- IN_PROGRESS
- BLOCKED
- COMPLETED
- NEEDS_VERIFICATION
- VERIFIED
- ACCEPTED
- CANCELLED

The project may have additional states, but mappings must be explicit. Do not treat COMPLETED as VERIFIED or VERIFIED as Founder ACCEPTED.

## 6.8 Automatic status and Manager flow

When an agent updates its status:
1. Project state is validated and committed.
2. A structured event is emitted.
3. Zara receives the event and updates the cross-project view.
4. Manager inbox is triggered.
5. Manager reads the latest task, dependency, ownership, and evidence records.
6. Manager chooses the next action.
7. If a new assignment is proposed, the Manager prepares it in the UI.
8. Founder approval is requested according to policy.
9. After approval, the appropriate adapter delivers the assignment.
10. Delivery acknowledgement and agent response are recorded.

This removes manual status copying. It does not imply that every agent host supports automatic remote assignment.

## 6.9 Agent dispatch capabilities

Each host adapter must publish what it can actually do:
- Receive a task.
- Send a prompt.
- Read task state.
- Post progress.
- Send/receive messages.
- Stream output.
- Cancel work.
- Return files or evidence.
- Report runtime/session state.

Codex, Claude Code, Antigravity, GitHub Copilot, and other tools may have different supported integration paths and limits. A capability is marked AVAILABLE only after a real connection and test. Otherwise it is MANUAL or NOT_SUPPORTED.

## 6.10 Manager Agent Dispatch

Every Manager report should include:
- Agent ID and role.
- Assignment ID or none.
- Current state.
- Next concrete action.
- Dependency or blocker.
- Action owner.
- Counts from canonical project state where available.

An idle agent remains visible. Zara must not infer that an agent is idle only because no recent event arrived; use explicit session/heartbeat data and mark unknown when presence cannot be confirmed.

## 6.11 Verification and acceptance

- Developer marks implementation COMPLETED and supplies evidence.
- Manager/reviewer checks acceptance criteria, diff, test results, and integration behavior.
- Reviewer marks VERIFIED only after evidence supports it.
- Founder marks ACCEPTED when product acceptance is required.
- Failed checks reopen work with a reproducible finding and owner.

## 6.12 LMADF compatibility strategy

Do not fork or silently rewrite the LMADF rules into a conflicting Zara-specific framework. Keep:
- The public Agent XYZ skill as the governance reference.
- Zara-specific adapter and data contracts in this repository.
- Project-specific instructions and role scopes in each project.
- A compatibility mapping between LMADF statuses and Zara's UI/domain model.

If a future LMADF update changes the lifecycle, record a versioned mapping and migration plan.

## 6.13 Related chapters

- Chapter 04 — Data and database design
- Chapter 05 — Backend and event contracts
- Chapter 09 — Security and approvals
- Chapter 12 — UI-to-backend integration map

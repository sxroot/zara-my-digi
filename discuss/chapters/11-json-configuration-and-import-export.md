# Chapter 11 — JSON Configuration and Import/Export

## 11.1 Purpose

JSON import/export should make Zara My Digi configurable and portable without requiring manual database edits for every new section, webhook, integration, workflow metadata, or project template.

JSON is a configuration interchange format, not an unrestricted database backup and not a way to bypass authorization.

## 11.2 Candidate import/export packages

A configuration package may contain:
- manifest with package ID, schema version, export timestamp, and product compatibility.
- selected UI section definitions and navigation metadata.
- project templates and non-secret project settings.
- agent role templates and capability declarations.
- workflow definitions or references, depending on engine support.
- webhook endpoint definitions without secret values.
- integration provider metadata and scope declarations.
- event schema references.
- report templates and dashboard layouts.
- resource references and dependency declarations.

## 11.3 What must never be exported by default

- OAuth access/refresh tokens.
- API keys, passwords, private keys, webhook signing secrets.
- Session cookies or authentication material.
- Personal data or private customer records.
- Production database contents.
- Private project files not explicitly selected.
- Unredacted execution payloads or logs.

Credential references may be exported as placeholders that must be reconnected on import.

## 11.4 Example manifest

The following is illustrative only; it is not a finalized schema:

```json
{
  "format": "zara-my-digi-config",
  "schema_version": "1.0",
  "package_id": "example-package",
  "exported_at": "2026-12-12T00:00:00Z",
  "requires": {
    "zara_my_digi": ">=0.1.0"
  },
  "sections": [],
  "projects": [],
  "agent_role_templates": [],
  "webhooks": [],
  "workflows": [],
  "integrations": [],
  "report_templates": [],
  "credential_placeholders": []
}
```

## 11.5 Import flow

1. Upload or select a JSON file.
2. Parse with strict size and nesting limits.
3. Validate against the declared schema version.
4. Reject unknown privileged fields and unsafe values.
5. Resolve package dependencies.
6. Preview creates, updates, conflicts, and removals.
7. Show affected projects, agents, integrations, and workflows.
8. Require approval for sensitive or destructive changes.
9. Apply as a transaction where possible.
10. Record import job, actor, package hash, and results.
11. Provide rollback or compensating actions where supported.

## 11.6 Export flow

1. Select configuration categories and project scope.
2. Preview included records.
3. Redact credentials and excluded personal data.
4. Validate the export manifest.
5. Generate a versioned file.
6. Record checksum and export history.
7. Allow approved download or Drive storage.

## 11.7 Dynamic sections and configuration

A future extension may allow a user to define a new navigation section or workflow form using a constrained schema. It must not permit arbitrary executable JavaScript, server-side code, SQL, or untrusted network destinations through a JSON file.

Prefer declarative components and registered action types. Unknown components should be rejected or rendered as unsupported, not executed.

## 11.8 Schema versioning

- Every package has an explicit schema version.
- Define compatibility and migration rules.
- Preserve unknown non-sensitive metadata only when safe and explicitly supported.
- Keep import preview separate from apply.
- Store the original package hash and migration report.
- Test older-version imports with fixtures.

## 11.9 Related chapters

- Chapter 05 — Backend and event contracts
- Chapter 07 — Workflow Studio
- Chapter 09 — Security and approvals
- Chapter 12 — UI-to-backend integration map

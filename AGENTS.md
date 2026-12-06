# AGENTS.md

## This Project
- Name: [fill in]
- Stack: [fill in]
- Run and test instructions: [fill in or link to README]

## Source of Truth
- Code and tests are the source of truth. Do not present planned work as completed.
- Report unverified information as "unknown" rather than making assumptions.

## Decisions
- Discussions and recommendations are not decisions. Only entries in the Active section of `docs/static/DECISIONS.md` or decisions explicitly approved by the owner are authoritative.
- Before working on a new feature or idea, check the Active section. If a conflict exists, stop and inform the owner. Never silently override decisions.

## Documentation
- Entries in `docs/static/` and archived content must not be edited. Changes in decisions require a new entry or change.
- Document each fact in one place only. Link instead of duplicating.
- Do not record status metrics, version numbers, or test results in documentation.
- Do not create new documents without a genuine need. If necessary, record the rationale in `DECISIONS.md` and add a row to the trigger table.

## Documentation Triggers
Before declaring a task complete, check this table and report which documents were updated, or state "none".

| Completed work | Documentation to update |
| --- | --- |
| Changed product behavior or objectives | `PRODUCT.md` / relevant specification |
| Changed components or their relationships | `ARCHITECTURE.md` |
| Selected or changed technology or direction | New entry in `DECISIONS.md` |
| Changed project setup or execution | `README.md` |
| Discovered unrelated ideas or findings | One line in `INBOX.md` |
| Fixed bugs or refactored code | None |

## Work Safety
- Keep changes small and focused. Review status and diff before committing.
- Do not push, merge, deploy, or perform destructive actions without the owner's approval.
- Do not read or expose `.env` files, keys, or credentials.
- Ask for clarification when requirements are ambiguous.

## Rules for This File
- Add a new rule only after the agent makes the same mistake twice.
- Keep each rule to one line. Trim this file if it exceeds one screen.

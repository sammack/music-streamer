# Overnight work order template

Status: TEMPLATE ONLY. Replace placeholders and record actual maintainer approval before execution. This template grants no permissions. See the [workflow](../overnight-agent-workflow.md).

- Work-order ID and date:
- Task/package ID and bounded objective:
- Repository and exact approved base commit:
- Included files/components; explicit exclusions:
- Required dependency evidence and gate records (G0-G6 as applicable):
- Acceptance criteria and verification commands:
- Allowed alternative task if blocked (default: none):
- Start window, local time zone, absolute stop deadline and maximum elapsed duration:
- Repair-attempt limit and reporting/shutdown reserve:
- Storage reserve, artifact/report roots and approved writable paths (literal absolute paths):
- Tool/model configuration; account/billing mode; spending allowance (default: no additional spend):
- Permissions: edits / downloads / installs / network / hardware operations / delegation / commit / push / PR / merge / publication (state each; default: not granted):
- Qualified launcher, timeout/recovery evidence and run-lock location; supervised rehearsal if not yet qualified:
- Physical fixture IDs, G3/G4/G5/G6 scope, lease/recovery evidence and manual blockers (or: no hardware):
- Reviewer method; self-review explicitly labelled if applicable:
- Required morning report and evidence destination:
- Maintainer approval: actual identity, date, approved work-order revision/content, source of approval and conditions:

Suggested agent instruction after approval:

```text
Read AGENTS.md, docs/development/linux-laptop-setup.md and
docs/development/overnight-agent-workflow.md. Execute only the attached
approved work order. Verify its dependencies, approvals and base revision.
Use the qualified bounds and permissions; preserve unrelated work and failed
evidence. Do not resolve pending decisions by assumption. Stop and report
when blocked or at the deadline. Use the morning-report template, include
exact absolute paths, and distinguish tests run from tests not run.
```

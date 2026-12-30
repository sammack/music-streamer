# Morning report template

Status: TEMPLATE ONLY. Copy to the run's local record before work and replace placeholders with observations. See the [workflow](../overnight-agent-workflow.md).

## Outcome

- Run ID, work-order ID and task ID:
- Status: running / completed / partial / blocked / failed / cancelled / interrupted:
- One-paragraph outcome and next action:
- UTC start/end, local time zone, deadline and actual elapsed time:
- Stop reason and repair attempts consumed:

## Authority and location

- Maintainer authorization and applicable gate evidence:
- Repository remote, base commit, branch and resulting commit hashes (or uncommitted):
- Literal absolute primary checkout, task worktree and this report's path:
- Absolute artifact paths and durable evidence references/hashes:
- Host/OS/kernel, Codex/tool versions and relevant qualified configuration:

## Changes and verification

- Changes made and relationship to acceptance criteria:
- Commands/checks actually run, exit results and evidence locations:
- Tests not run, with reasons; hardware observations separate from simulation:
- Failed attempts, limitations and unresolved findings:
- Review method/reviewer and findings; state self-review when applicable:
- Completion criteria satisfied or still missing; metrics not evaluated where invalid:

## Handoff and recovery

- Git working-tree state; staged/unstaged/untracked changes and ownership:
- Commit/push/PR/merge actions actually performed, or not authorized/not attempted:
- Active/orphaned processes, jobs and leases; cleanup performed or quarantine needed:
- Physical device/power/playback/network state, or hardware not accessed:
- Artifacts preserved, remaining disk space, backup state and retention concerns:
- Usage/billing limits encountered (omit credentials):
- Blockers and exact manual action needed:
- Outstanding decisions, each labelled proposed or approved with record:
- Recommended next bounded task and approvals required:

If interrupted, state what is known, what is unknown and how it was reconciled. Never replace missing evidence with a successful status.

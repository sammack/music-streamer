# Bounded overnight agent workflow

Status: Operating guide requested by the maintainer for the dedicated Ubuntu laptop. No scheduler, runner, new credentials or hardware recovery has been implemented or enabled. Numeric defaults below are recommendations for a recorded work order. The maintainer prefers steady overnight progress over maximum throughput.

## Authority and approval gates

The repository is the source of truth. Read the [bootstrap guide](linux-laptop-setup.md) and applicable AGENTS.md files at every fresh start. Keep accepted decisions, proposals and observed evidence distinct. A work order can authorize routine work within its scope; it cannot silently override the constitution, pending licences or hardware qualification.

| Boundary | Required authority or evidence |
|---|---|
| Host bootstrap | Current maintainer setup request and recorded scope; OS installation is performed by the maintainer |
| Overnight task | Maintainer-approved work order naming task, base revision, allowed changes, verification, deadline and permissions |
| New HIL code | G0 design/scope approval and G1 operative licences for each implementation area |
| Host/capture backend | G2 scoped host qualification; baseline setup inspection can help establish this gate |
| Physical power, flash or playback | G3 for the actual fixture plus task authorization and exclusive resource ownership |
| Timing/comparison claims | G4 measured calibration and applicability; unsupported metrics remain not evaluated |
| Experimental network traffic | G5 approved framing/rate and bench network scope |
| Unattended physical operations or remote CI | G6 for the specific recovery/access expansion and demonstrated bounded shutdown/recovery |
| Architectural, licensing or security changes; purchases; releases | Explicit maintainer approval under repository governance |
| Commit, push, PR creation, merge or publication | Explicit work-order permissions for each action; initial default is local changes and report only |

G0-G6 definitions and evidence requirements live in the [HIL implementation plan](../hil-implementation-plan.md). An approved overnight software task does not establish G6. Missing gates block only dependent work; planning and approved documentation may continue. Never mark approval from elapsed time, successful compilation, a previous agent's assertion or an unanswered question. Record maintainer, date, reviewed revision, scope and conditions with the decision.

## Work order and task selection

Use the [work-order template](templates/overnight-work-order.md). Store the approved record in the repository when suitable, with private machine details in local configuration. Chat approval can authorize the record, but an agent must accurately transcribe its scope and cite it; never sign as the maintainer. Empty or ambiguous permissions mean no additional authority.

Start with one named work package or smaller reviewable slice. Dependencies and entry gates must be satisfied by linked evidence. Keep [backlog](../hil/implementation-backlog.csv) IDs stable and statuses consistent with the plan. An entire milestone is not the default overnight scope. If the named task is blocked, report it; select an alternative only if the approved order explicitly includes it. Do not turn a blocked implementation task into unlimited research.

The coordinator, worker and reviewer are roles. Initially perform them sequentially; a separate reviewer session should receive requirements, base revision, diff and test evidence. If the same session performs review, label it self-review. Multi-agent work is optional and requires explicit delegation permission in the work order or applicable instructions. Use separate worktrees for editing workers and exactly one physical bench owner. Additional agents are not a substitute for passing tests.

## Preflight and isolation

1. Record run ID, UTC start, local time zone, absolute stop deadline, approved work order and base commit. Suggested initial limits: one task, four hours total, two repair attempts, no additional paid usage, no hardware and no push/merge. A shorter limit may be chosen for rehearsal.
2. Inspect Git status, branch and remote. Fetch only when authorized. Do not automatically pull into an active task, update dependencies or switch the base revision mid-run. Preserve dirty/unrelated work; use an isolated task checkout or stop.
3. Create a uniquely named branch/worktree at the approved base, inspect status there and record its absolute path. Resolve the actual repository path instead of assuming Windows or the example Linux path. A fresh worktree is file isolation, not a security boundary.
4. Check applicable instructions, licences, dependencies, permissions, installed tool versions, available disk space, mains/suspend configuration and account availability. Avoid printing credentials or uploading private logs. No repeated login retries when usage/authentication is blocked.
5. Reserve a unique local run directory outside Git under the qualified writable state root. Suggested layout: `$HOME/.local/state/music-streamer/overnight/<UTC-date-time>-<task-id>/`, containing `work-order.md`, `morning-report.md` and diagnostics. Resolve and record literal absolute paths; never reuse a prior run's directory. Copy the work order and morning-report template there before work, mark status `running`, and record progress after meaningful steps. This provides a recoverable partial handoff if the agent exits.
6. Verify no other scheduled agent run is active. The eventual launcher must hold a host-local exclusive run lock for the entire job. Physical work additionally needs the HIL lease with stale-owner fencing; scheduler locking is not a replacement.

## Execute, verify and review

Implement only the approved slice, using small changes. Record relevant commands, results, limitations and artifact references as work progresses. Run meaningful applicable checks; do not create tests merely to mirror documentation. Use synthetic instrumentation signals for measurements. Do not fetch or reconstruct protected music as test material.

Allow no more than the approved repair attempts after a failed verification. Preserve failed attempts and their evidence. Stop earlier for a permission/gate failure, physical intervention, uncertain fixture identity, disk reserve breach, quota/authentication failure, unexpected security-sensitive scope or deadline risk. Report `blocked` or `partial` rather than manufacturing completion. Do not repeatedly rerun until a transient failure disappears without explanation.

Leave time for review, cleanup and reporting. The review pass checks the diff against the work order, governance and test evidence. Fix findings only within the remaining scope and budget. Record unresolved findings. Completion requires the package's actual acceptance evidence, not the worker's confidence or successful agent exit code.

Without commit authorization, leave a coherent diff in the named worktree. If commits are authorized, stage only task files, inspect the staged diff and record the resulting hash. Push/PR/merge/release permissions remain separate. Do not force-push, amend unrelated commits, discard user changes or merge main automatically. A task is not complete until its handoff identifies exactly where the result lives.

## Deadlines, interruption and physical safety

A prompt asking an agent to stop is not an enforced timeout. Before scheduled use, qualify an external launcher/supervisor with a wall-clock limit, exclusive run lock, durable status, bounded process-group cleanup and a failure report if the agent cannot write one. Select its implementation and permissions separately; this documentation does not install a daemon or write project code before G1.

Start with a manually launched, supervised rehearsal, then a bounded manually launched overnight job; add a timer only after the launcher works. Configure local time zone, start window, missed-run behavior (skip rather than catch up), one invocation per window and no overlapping runs. Do not simply enable a timer that reruns an unbounded chat. Keep enough time before the final deadline for shutdown/reporting.

On software interruption, preserve the worktree, diff, partial report, run state and diagnostics. On restart inspect them before deciding whether to resume; do not launch duplicate jobs or repeat external side effects blindly. If a process outlives the agent, reconcile its ownership and state. Do not claim a hard kill completed cleanup.

Physical jobs need additional proof that controller loss, cancellation and deadline expiry stop playback/traffic or leave resources quarantined. Firmware watchdogs, bounded operations and the HIL lease must be tested first. If manual BOOT/RESET, cabling or power recovery is needed, stop and list the operator action. No unattended flashing/playback/fault injection while G6 or the corresponding recovery evidence is missing. Pause heavy builds during initial measurement and record actual load.

Keep the bench local. Do not expose it as an unrestricted public GitHub Actions runner; GitHub warns that untrusted PR code can compromise persistent self-hosted machines. Use hosted checks for ordinary external contributions and design a separately authorized physical-job path later. See [GitHub's self-hosted runner guidance](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners).

## Morning handoff

Complete the [morning-report template](templates/morning-report.md) in the local run directory whether the run succeeds, blocks or fails. Report the absolute path prominently. Finalize the status as `completed`, `partial`, `blocked`, `failed` or `cancelled`; use `interrupted` during restart reconciliation when the prior process's outcome is uncertain. A dead agent may leave `running`; the launcher/recovering session must make that uncertainty explicit rather than claiming success.

The report must identify scope and approvals, exact revision/worktree, actual changes, verification and evidence, review findings, residual processes/leases/hardware state, blockers and next action. A concise redacted summary and durable evidence links may be committed only with authorization. Raw audio, large logs, credentials and private host details stay outside Git; do not automatically delete them or publish them.

At morning review, the maintainer can accept the result, request corrections, approve a gate or approve the next work order. Carry those records into the repository. Chat memory and local reports alone must not become the only record of accepted architectural decisions.

## Immediate next session

Bootstrap and inspect the Ubuntu laptop, document qualification gaps, and prepare a concrete first work order. Rehearse with documentation before scheduling. W00/W01 remain the next implementation decision packages; do not start product code or infer that documenting this workflow accepted ADR-007. Use the installed CLI's help and current [Codex automation documentation](https://learn.chatgpt.com/docs/non-interactive-mode) when preparing a later launcher. No extra orchestration framework or API spend is required to document and rehearse the workflow.

# Linux laptop bootstrap for development agents

Status: Maintainer requested this setup and overnight workflow documentation. Ubuntu, Git and GitHub CLI are now reported installed; exact versions and Codex readiness require inspection. Host qualification, task permissions and HIL implementation gates remain open. This guide does not approve ADR-007 or adopt any implementation licence.

## Read this on the new machine

You are bootstrapping a dedicated development host for music-streamer. Do not depend on the previous chat, a previous agent's memory or tools installed on the Windows machine. Read, in order:

1. [AGENTS.md](../../AGENTS.md), [CONSTITUTION.md](../../CONSTITUTION.md) and [LICENSING.md](../../LICENSING.md).
2. [ROADMAP.md](../../ROADMAP.md) and the [decision log](../decisions/README.md), including proposed [ADR-007](../decisions/0007-agent-accessible-hil.md).
3. This guide, the [overnight workflow](overnight-agent-workflow.md) and its templates.
4. The [HIL implementation plan](../hil-implementation-plan.md), [backlog](../hil/implementation-backlog.csv), [infrastructure design](../hil-infrastructure-design.md), [inventory](../hardware/inventory.md) and relevant [wiring proposal](../hardware/hil-wiring-plan.md).

First inspect the actual machine and repository, then report the next eligible action. If implementation gates are unresolved, complete useful setup inspection/documentation within the current request and report those gates. Do not infer approval or fabricate qualification results.

## Known facts and intended arrangement

| Item | Maintainer-confirmed information or status |
|---|---|
| Dedicated laptop | MSI PS42; Intel Core i7-8550U; 16 GB RAM; 256 GB SSD |
| Operating system | Ubuntu installed, maintainer-reported; exact release/kernel not yet recorded |
| Agent client | Codex readiness to inspect; Plus account available; Git and GitHub CLI installed, maintainer-reported |
| Remote arrangement | Phone/Mac through the always-on Windows desktop, then home-LAN SSH to Ubuntu; end-to-end verification pending |
| Work cadence | Overnight progress is sufficient; throughput is not the priority |
| Physical equipment | Use the inventory; ordered does not mean received or connected |
| Current readiness | Linux capture, board flashing, unattended recovery and overnight scheduling have not been tested |

Use the laptop for development, USB device control, capture and analysis. The Pi Zero 2 W remains an experimental source/node, not the default build host. Start with one active engineering task and a subsequent review pass. These operating defaults do not select product architecture or make OpenAI a mandatory project dependency.

## 1. Prepare Ubuntu and the checkout

The maintainer has installed Ubuntu. Record the exact installed release and image provenance where known; do not reinstall, repartition or change firmware. For Codex/SSH setup and remote access, follow the [Windows-to-Linux setup guide](windows-to-linux-remote-setup.md). Its execution prompt provides the bounded setup request for the Ubuntu agent; Windows and phone actions remain a separate handoff.

After installation, inspect available tools before proposing missing packages. A minimal suggested package set is `git`, `ca-certificates`, `curl`, `build-essential`, `python3`, `python3-venv`, `python3-pip`, `alsa-utils`, `usbutils`, `pciutils` and `tmux`. Install only needed packages under the maintainer's host-setup authorization; record their actual versions. Do not install ESP-IDF, extra drivers, audio bindings or a large agent framework speculatively. Choose those against W02/W11 and applicable licences.

Suggested Linux locations follow; expand `$HOME` on this machine and report literal absolute paths in the host record. They are defaults to confirm, not existing directories:

| Purpose | Suggested location |
|---|---|
| Primary checkout | `$HOME/projects/music-streamer` |
| Task worktrees | `$HOME/projects/music-streamer-worktrees/<task-id>` |
| Local run records and private machine configuration | `$HOME/.local/state/music-streamer/` |
| Raw HIL artifacts | `$HOME/music-streamer-artifacts/` |

Use the existing checkout if present. Never overwrite or reset it to match this guide. For a new checkout, authenticate with GitHub using established tools and the maintainer's account; verify the remote is `sammack/music-streamer`. HTTPS clone example:

```bash
mkdir -p "$HOME/projects"
git clone https://github.com/sammack/music-streamer.git "$HOME/projects/music-streamer"
cd "$HOME/projects/music-streamer"
git status --short --branch
git remote -v
git log -1 --oneline
```

For an existing checkout, inspect status and branch before `git fetch origin`. Fast-forward the intended branch with `git pull --ff-only` only when clean and appropriate; stop on divergence instead of resetting or rebasing unrelated work. Confirm the documentation commit is present. A commit made on the Windows machine is unavailable here until it has been pushed; if this guide is missing from GitHub, ask the maintainer to push it. Do not copy assumptions from an older checkout.

Configure Git identity from the maintainer's chosen values; do not invent an author or enable credential storage in the repository. Never copy Windows credentials, SSH private keys, Codex authentication files or an entire home directory into Git.

## 2. Verify Codex and permissions

Inspect `codex --version`, `codex --help`, `codex exec --help` and `codex login status`. Use ChatGPT sign-in for the existing subscription. Do not add an API key, buy credits or switch billing modes without authorization. Account limits are variable; record limits encountered and stop rather than looping through authentication or payment attempts.

Read the current official [CLI setup](https://learn.chatgpt.com/docs/cli), [authentication guide](https://learn.chatgpt.com/docs/auth?surface=cli), [non-interactive guide](https://learn.chatgpt.com/docs/non-interactive-mode) and [plan usage guidance](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) if installed behavior differs. Record the client version used for each overnight run. Verify CLI options locally before using examples below; flags can change.

Keep host and project settings distinct. Inspect applicable Codex configuration, rules, skills and MCP servers without printing secrets. Repository guidance is instruction, not an OS sandbox. Use workspace-scoped writes and normal user permissions. Do not disable sandboxing, grant passwordless sudo, install unreviewed hooks/MCP servers or register the laptop as a public self-hosted CI runner to avoid an approval prompt. Network services require an authorized scope, such as the narrow LAN SSH setup in the remote guide; never expose Codex directly. Record any additional local writable roots needed for worktrees, reports or artifacts and qualify those permissions in daylight.

First run Codex interactively in the checkout. A suitable initial prompt is:

```text
Read AGENTS.md and docs/development/linux-laptop-setup.md, then follow its
reading order. This is the MSI PS42 Ubuntu bootstrap session. Inspect the
checkout, installed host tools and Codex permissions. Record observed facts,
pending setup and approval gates. Work within my current setup request;
do not start product implementation, mark proposed decisions accepted,
operate hardware, enable scheduling or spend money. Give exact absolute
paths and the next eligible task. Ask only for missing approvals needed
for a concrete next action.
```

## 3. Record and qualify the host

Create W02's `docs/hil/host-qualification.md` when collecting real evidence. It is not created as a passing checklist by this guide. Include:

- Date, operator, repository commit, literal checkout/worktree/artifact/report paths, available disk space, CPU/RAM, Ubuntu release, kernel and tool versions. Useful discovery commands include `cat /etc/os-release`, `uname -r`, `lscpu`, `free -h`, `df -h`, `lsusb`, `aplay -l` and `arecord -l` when installed. Redact serial numbers, hostnames and network details before committing.
- Installed packages and Codex settings relevant to reproducibility, approved changes and rollback steps; keep private configuration outside Git.
- Power and cooling observations. Keep the laptop ventilated and on mains power. Configure the desktop's plugged-in suspend/lid behavior deliberately with the maintainer; test actual behavior. Do not globally disable thermal protection or unattended security updates. Avoid scheduling maintenance during measurements.
- Intended run window, time zone, report/artifact paths, storage reserve and cleanup ownership. Suggested first defaults are one task, up to four hours including review/reporting, at most two repair attempts, and 20 GiB free before starting. Confirm and record these values in a work order before use.
- Scarlett Solo Gen 3 enumeration and proposed ALSA/capture backend. Ubuntu device enumeration is not proof of independent simultaneous inputs, supported actual rates, no mixing or reliable overrun detection. W08/W10 must establish those properties and calibration. Do not claim model compatibility from this guide.
- Stable USB identity and permissions for each received board. Inspect device ownership before proposing a narrow group/udev change; do not use root agents, world-writable devices or hardcoded `/dev/ttyUSB0` identity. Test access after any required logout/login.
- A daylight rehearsal of task isolation, report writing, permission failures and deadline cancellation before overnight use. HIL recovery qualification is separate.

Pause unrelated heavy builds during initial audio captures, record host load, and evaluate its effect rather than assuming accuracy. Store raw captures outside the checkout. On the 256 GB SSD, estimate each run's storage before launch and preserve failed/partial data. Never automatically delete evidence to meet the reserve. A backup destination and retention policy remain to be agreed before long captures; external storage is optional, not ordered.

Basic OS/Codex setup requested by the maintainer does not need to wait for complete capture qualification. G2 remains pending until its scoped evidence exists. New project code still requires G0/G1, physical actions G3 and measurement claims G4, as defined in the HIL plan.

## 4. Rehearse before scheduling

Use a documentation-only task with explicit permission, no hardware and a short deadline. Follow the overnight workflow manually, create the morning report, inspect the resulting diff and verify that an interruption leaves recoverable state. Then rehearse a bounded non-interactive run with the installed client's permissions. Do not enable recurring scheduling merely because a terminal command succeeded.

Initial success means a cleanly isolated task, truthful verification, a reviewable change and a useful report. It does not require product code, working audio or a multi-agent framework. The first implementation decision packages remain W00/W01. Leave their gate status pending until the maintainer explicitly approves the relevant records.

For Ubuntu installation reference, use Canonical's [Ubuntu Desktop installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop). For operating procedure and morning handoff, continue with the [overnight workflow](overnight-agent-workflow.md).

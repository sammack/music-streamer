# Ubuntu setup for remote Codex work through Windows

Status: Maintainer-selected arrangement; instructions, not a verification record. Ubuntu, Git and GitHub CLI are reported installed. Versions, Codex authentication, SSH and phone/Mac access remain to be verified on the actual machines.

## Objective and authority

**Phone or Mac -> always-on Windows ChatGPT desktop app -> home-LAN SSH -> Ubuntu MSI PS42 -> repository and HIL hardware.**

Ubuntu owns builds, files and future USB/audio operations. Windows provides the remote interface. Both hosts must stay awake and online. The Linux desktop app is optional; direct phone pairing to Linux is not required. Consult the current [remote connections guide](https://learn.chatgpt.com/docs/remote-connections) for platform support and available UI.

These instructions are for Codex on Ubuntu. Read [AGENTS.md](../../AGENTS.md), the [bootstrap guide](linux-laptop-setup.md), [overnight workflow](overnight-agent-workflow.md) and governing documents first. When asked to execute this setup, complete the routine steps within that authorization instead of stopping at a plan. Reading this file alone does not authorize changing a host.

Scope: required packages, the existing user's Codex CLI, OpenSSH, a verified Windows public key, a narrow allowance in an existing firewall and reversible mains-power suspend settings. No product code, HIL operations, unattended scheduler, public Codex listener, router change, broad firewall change, passwordless sudo, purchase or billing change is included. Use sudo only for named host configuration steps. Use native prompts/browser login for credentials; never ask for passwords or private keys in chat. This setup does not resolve HIL implementation or recovery gates.

## 1. Inspect the actual host and preserve its state

Verify this is the intended Ubuntu laptop and normal development user. Useful discovery commands, run individually, are:

```bash
whoami
pwd -P
cat /etc/os-release
uname -m
git --version
gh --version
command -v codex
ip -brief address
ip route
df -h "$HOME"
```

Inspect Git status/branch/remote, SSH configuration and service/socket state, firewall and power settings. A missing command or inactive service is an observation; continue independent inspection. Do not print credential stores. Create a private, uniquely named setup directory under `$HOME/.local/state/music-streamer/setup/` for observations, backups and rollback notes; record its literal absolute path. Keep private machine/network details outside Git.

Reuse the existing user and checkout; follow the bootstrap clone procedure only if needed. Preserve unrelated work, SSH keys/configuration and existing host policies. Never reset/clean the checkout or replace the user's configuration wholesale.

## 2. Verify required software and Codex

Install only missing prerequisites from Ubuntu's configured sources: `openssh-server`, `openssh-client`, `ca-certificates`, `curl` and optionally `tmux`. Git and `gh` are reported installed. Use `sudo apt update` followed by `sudo apt install` with the actual missing package names; no distribution upgrade. Let the maintainer authenticate through the local sudo prompt if necessary.

If CLI Codex is missing, follow the [official installation guide](https://learn.chatgpt.com/docs/cli). The documented installer is `https://chatgpt.com/codex/install.sh`; download it to the setup directory, inspect its scope and execute as the development user, not root. Preserve an existing installation unless an update is actually needed. Check `codex --version`, `codex --help` and `codex login status`. If needed, run `codex login` and let the maintainer complete ChatGPT sign-in using Plus. Do not substitute GitHub authentication or add an API key.

The Windows app launches remote Codex through the Ubuntu user's login shell. Inspect the real shell and installed executable location. If necessary, append its user-owned executable directory to the appropriate login profile, preserving contents and avoiding duplicate entries. Verify remotely in step 5; an interactive terminal's PATH is not sufficient evidence. Do not open a standalone Codex app-server network port: the desktop app manages the SSH connection.

## 3. Prepare OpenSSH and key access

Follow [Ubuntu's OpenSSH guide](https://ubuntu.com/server/docs/how-to/security/openssh-server/). Inspect `ssh.service` and `ssh.socket`; preserve the installed activation method and enable/start its appropriate unit. Ubuntu can use socket activation, so an inactive service alone need not mean failure. Validate with `sudo /usr/sbin/sshd -t`, unit status and `ss -ltn`; record the actual listener.

Find the Ubuntu home-LAN address and confirm the Windows client's LAN address. Do not guess a subnet or mistake a VPN/virtual interface for the home LAN. DHCP reservations can be suggested for stable addresses; router configuration is outside this task.

Inspect the firewall. With active UFW, use `ufw --dry-run` to prepare a TCP/22 allowance from the confirmed Windows address, then apply it only if an equivalent rule is absent. Do not reset/disable UFW, add a broad `allow OpenSSH`, remove unrelated rules or enable an inactive firewall as part of this task. Report inactive UFW accurately: the SSH listener is not thereby restricted to Windows. Respect other firewall/VPN policies and report conflicts. See [Ubuntu's firewall guide](https://ubuntu.com/server/docs/how-to/security/firewalls/).

Obtain a Windows public key and fingerprint through a trusted local transfer. Reuse an appropriate existing key; otherwise the Windows user/agent should create an Ed25519 key, with passphrase/SSH-agent handling, without overwriting any file. Only `.pub` content and its fingerprint go to Ubuntu; the private key stays on Windows.

Verify the supplied fingerprint, then append that key exactly once to the Ubuntu user's `~/.ssh/authorized_keys`, preserving existing keys. Ensure user ownership and modes 700 for `.ssh` and 600 for `authorized_keys`; inspect parent permissions if needed. Do not recursively change home-directory permissions or trust arbitrary downloaded keys. If no Windows key has been supplied, complete independent work and provide the exact public-key handoff needed.

Give the Windows user the Ubuntu host-key fingerprint from the public host key:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compare it before accepting the first connection. Never disable host-key checking or automatically replace a changed known-host entry.

## 4. Keep authentication changes reversible

Keep the local Ubuntu console and any working remote session available. Inspect effective `sshd -T` settings, includes and Match rules. For connection-specific settings use `sshd -T -C` with the real user/address parameters. Refer to the installed manual and [OpenSSH configuration reference](https://man.openbsd.org/sshd_config).

Preserve suitable existing policy. Use a backed-up dedicated drop-in only where needed; check directive precedence rather than assuming a later file overrides an earlier value. Use public-key login and prohibit root login for this connection. Do not remove existing MFA, other users' access or local password/sudo access. Report changes affecting unrelated users instead of applying them globally.

Do not disable SSH password/keyboard-interactive authentication until a fresh Windows public-key-only login succeeds. For an authorized change, validate with `sshd -t` before reload, check the effective result and reconnect from Windows before closing the old session. On failure restore only this session's change, validate again and retain diagnostics. A written configuration or loopback test is not proof of Windows access.

## 5. Hand off to Windows and test the real path

Provide a private handoff with actual Ubuntu username, LAN address, port, host-key fingerprint, installed Windows public-key fingerprint, repository path and setup-report path. Use literal absolute paths. Supply this SSH alias with placeholders replaced by actual values; the Windows agent/user appends it to their existing SSH config:

```sshconfig
Host music-streamer-hil
    HostName <actual-Ubuntu-LAN-address>
    User <actual-Ubuntu-user>
    Port 22
    IdentityFile <actual-Windows-private-key-path>
    IdentitiesOnly yes
```

From Windows PowerShell, compare the first-connection host fingerprint and test:

```powershell
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no music-streamer-hil
ssh music-streamer-hil 'hostname; whoami; pwd; command -v codex; codex --version'
```

Also test through the actual remote login shell the app uses. A key passphrase may be supplied through the Windows SSH agent. Mark Windows tests pending until observed or reported; the Ubuntu session cannot claim them from local checks.

On Windows, open the ChatGPT/Codex desktop app, add this SSH host under **Settings -> Connections -> SSH**, and select the actual Ubuntu repository directory. In that remote project, run `pwd`, `uname -s`, `git rev-parse --show-toplevel` and `codex --version`. Verify Ubuntu and its checkout, then read that checkout's AGENTS.md. Do not accidentally continue against `C:\projects\music-streamer` on Windows.

Pair the phone with Windows under **Settings -> Connections -> Control this PC**, using the same account/workspace. From the phone, open the Windows host's remote-project chat and request a read-only repository status; confirm Ubuntu executed it. On Mac, use **Control other devices** for Windows when available, or a separate SSH project connection to Ubuntu. Record actual app/rollout availability and test results; do not claim Mac pairing or phone access succeeded before testing. Avoid concurrent editing in the same worktree. Follow the official remote guide if labels differ.

## 6. Availability, rollback and completion report

Inspect desktop power keys and old values for the logged-in Ubuntu user. Configure automatic suspend on mains power to be off for this dedicated host, recording a reversible change. Keep battery safeguards, thermal protection, screen locking and security updates. Do not mask sleep targets globally. Leave the lid open initially; qualify actual plugged-in idle behavior. Windows power and remote pairing require Windows-side setup, not changes to Ubuntu. Record reboot/sign-in recovery limitations rather than promising unattended recovery.

Save a private report containing actual versions, absolute paths, packages/configuration changed, backups and exact rollback actions, service/socket state, firewall scope, public-key fingerprints, effective authentication, remote PATH checks and power settings. Remove only added entries or restore changed values during rollback; do not purge pre-existing packages/keys. No private keys, tokens or full authentication logs go in Git. A redacted W02 host record may describe partial qualification; capture remains unqualified.

Report each acceptance check as **passed / failed / pending**:

- Ubuntu user's Codex installed and authenticated.
- Windows key-only login with verified host identity.
- Codex available to the remote login shell.
- Windows app's remote-project commands confirmed on Ubuntu.
- Phone -> Windows -> Ubuntu round trip.
- Mac access method tested.
- Plugged-in idle behavior and remaining restart limitations recorded.

Finish independent steps before requesting a missing public key, native sudo/sign-in interaction or Windows/phone test. Pending external interaction is not a failed test. Leave product implementation, hardware and scheduling gates unchanged.

## Prompt to give Codex on Ubuntu

```text
Read AGENTS.md, docs/development/linux-laptop-setup.md and
docs/development/windows-to-linux-remote-setup.md. Execute the Ubuntu side
on this MSI PS42. Ubuntu, git and gh are installed. I authorize required
packages, Codex CLI setup with my Plus sign-in, OpenSSH setup, installing
my verified Windows public key, a narrow Windows-source SSH allowance in
an already active firewall, and reversible mains-power suspend settings
as described. Preserve existing configuration, keys and unrelated work.
Use native prompts for sudo/sign-in. Do not change the router, expose a
public Codex service, enable timers, spend money, operate HIL hardware or
start product implementation. Complete independent steps before asking
for missing inputs. Give exact Windows connection instructions and a
private report with literal absolute paths and passed/failed/pending
checks. Do not commit or push unless separately authorized.
```

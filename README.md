# Dex Infrastructure

Dex Infrastructure is an Ansible project for provisioning and operating standalone Debian 13 VPSs. Run the playbooks from your computer over SSH to apply a repeatable host baseline, then use the same inventory to verify the result and run routine maintenance.

The baseline manages SSH, a host firewall, security updates, and system health checks. Docker Engine with Compose, single-node K3s, and encrypted Restic backups are opt-in. You can apply the full baseline or run a smaller playbook for a specific operation.

## Quick start

### 1. Check that you can connect

You need a Debian 13 VPS with systemd, a working SSH key, and a login with root or sudo access. Verify the server’s SSH host key through your provider before accepting it. Keep a working SSH session and the provider console available while applying the firewall and SSH settings.

Install Ansible on the controller. If you already have system Ansible, use the commands below. With [Mise](https://mise.jdx.dev/), have [uv](https://docs.astral.sh/uv/getting-started/installation/) on your `PATH`, then run `mise trust` and `mise install` from the repository root. Prefix the Ansible commands with `mise exec --` unless Mise is active in your shell.

### 2. Create your inventory

From the repository root, copy [`hosts.example`](hosts.example) if you do not already have a `hosts` file.

```sh
test -e hosts || cp hosts.example hosts
```

Open `hosts` and update these settings first.

| Setting | What to enter |
| --- | --- |
| `ansible_host` under `vps-01` | Your VPS IP address, hostname, or OpenSSH host alias |
| `ansible_user` under `vps-01` | The SSH user you already use. The example host uses `deploy`. A host-level setting takes precedence over `vps.vars`. |
| `vps_distribution` and `vps_distribution_major_version` under `vps.vars` | The expected platform and release. The example uses `Debian` and `"13"`. |
| `ssh_allowed_cidr` under `vps.vars` | The IPv4 network your SSH connection comes **from**. For a single IPv4 address, use its `/32` CIDR. For a single IPv6 address, use `/128` with `ssh_allowed_ipv6_cidr`. |

To find your client address, run `printenv SSH_CONNECTION` in your existing SSH session on the VPS. The first field is the address the VPS sees.

Check that `ansible_ssh_private_key_file` points to your private key on the controller. Remove that setting if you use the identities configured in your SSH client. Keep your current SSH port on the first run. If it is already different from 22, set `ansible_port` under the host and `ssh_port` to that same port.

If you normally connect using an alias in `~/.ssh/config`, use that alias in `ansible_host` so OpenSSH matches its settings. [Use an OpenSSH host alias](docs/SECURITY.md#use-an-openssh-host-alias)

All shared settings live under `vps.vars`. For multiple servers, add entries under `vps.hosts` and put any per-host overrides on those entries. Ansible reads `hosts` automatically, and Git ignores it. Keep passwords and private keys outside the inventory. [SSH configuration guide](docs/SECURITY.md)

### 3. Check, apply, and verify

If the VPS lacks system Python 3, run `ansible-playbook playbooks/prepare.yml` first. If your login requires a sudo password, add `--ask-become-pass` to each playbook command.

```sh
ansible-playbook playbooks/site.yml
```

`site.yml` runs preflight to check the target OS and inventory settings, then applies the baseline one host at a time. Run `playbooks/preflight.yml` separately if you want to check the host before deploying. After applying the baseline, open a **new SSH session** and confirm you can log in and use sudo before closing your original session.

```sh
ansible-playbook playbooks/verify.yml
```

Verification reports a per-host verdict and lists failed checks for services, timers, security policy, and any enabled runtimes or backups. [Validation checklist](docs/VALIDATION.md)

## What the baseline sets up

| Area | Default behavior |
| --- | --- |
| Access | Key-only SSH, existing root key access preserved during setup, and Fail2ban |
| Firewall | SSH from the configured management networks. Extra public TCP ports are opt-in. |
| System | Debian security updates, AppArmor, time synchronization, log rotation, and bounded journals |
| Maintenance | Resource checks every 15 minutes and a weekly Lynis audit |
| Backups | Optional Restic backups of `/etc` with repository checks and separately enabled snapshot retention |
| Container infrastructure | Optional Docker Engine with Compose and single-node K3s |

The default firewall policy is for a standalone host. Enabling Docker or K3s adds forwarding rules for its standard bridges. Review existing rules before using custom container networks or routing. [Full service and timer list](docs/VPS.md#services-and-timers)

## Enable containers and backups

- **Docker and K3s.** Set `vps_docker_enabled` or `vps_k3s_enabled` to `true` in `hosts`. The full baseline installs the selected runtimes. To add them to an existing deployment, run `playbooks/infra.yml`. It applies their firewall rules and waits for the selected runtimes to be ready. K3s requires swap to be disabled and uses the release pinned in `vps_k3s_version`. [Container setup and readiness checks](docs/INFRASTRUCTURE.md)
- **Restic.** On a fresh host, apply the baseline before enabling backups. Then set `vps_backup_enabled: true` and run `playbooks/backup-setup.yml`. It prompts for the Restic encryption password, initializes the repository if needed, enables the timers, and takes the first backup. The default repository is `/var/backups/restic` on the VPS. Set `vps_backup_repository` to an off-host destination to recover from VPS disk loss. Test a restore, and plan separate backups for application data, Docker volumes, and K3s state. [Backup and recovery guide](docs/RECOVERY.md)

## Routine operations

| Task | Command |
| --- | --- |
| Get a per-host health and security verdict | `ansible-playbook playbooks/verify.yml` |
| Apply firewall or SSH policy | `ansible-playbook playbooks/harden.yml` |
| Install base tools and configure maintenance | `ansible-playbook playbooks/server.yml` |
| Update health, audit, or backup timers | `ansible-playbook playbooks/maintenance.yml` |
| Install the selected container runtimes | `ansible-playbook playbooks/infra.yml` |
| Run a Lynis audit now | `ansible-playbook playbooks/audit.yml` |
| Set up Restic and take the first backup | `ansible-playbook playbooks/backup-setup.yml` |
| Run a configured Restic backup now | `ansible-playbook playbooks/backup.yml` |

Add `--limit vps-01` to target one host. Use the [SSH migration procedure](docs/SECURITY.md#change-the-ssh-port) before changing ports on an existing VPS. Set up a [Restic repository and test a restore](docs/RECOVERY.md) before relying on scheduled backups.

See the [terminal toolkit](docs/VPS.md#terminal-toolkit) for commands to inspect configuration, logs, disk space, and listening ports on the VPS.

## Repository layout and validation

| Path | Purpose |
| --- | --- |
| `hosts.example` | Shareable inventory template with feature switches and defaults |
| `playbooks/` | Entry points for setup, verification, and routine operations |
| `roles/` | Debian implementation and reusable tasks, templates, and handlers |
| `checks/` | Controller-only checks for the example inventory |
| `docs/` | Deployment, networking, validation, and recovery procedures |

Run `mise run check` to run the same lint and inventory validation as CI. It uses `hosts.example` and runs on the controller. Use a disposable Debian 13 host or VM for testing firewall, SSH, services, and backups. [Architecture](docs/ARCHITECTURE.md) · [Validation guide](docs/VALIDATION.md)

## Troubleshooting

| If you see | Check |
| --- | --- |
| Inventory failed to parse | Run from the repository root and confirm `hosts` exists and contains valid YAML. |
| Preflight rejects the address | Replace the documentation-only address in `hosts` with your VPS address. |
| `Permission denied (publickey)` or `Permission denied (publickey,password)` | If plain SSH works through a host alias, use that alias in `ansible_host` and check for inventory overrides. See [Use an OpenSSH host alias](docs/SECURITY.md#use-an-openssh-host-alias). |
| `Missing sudo password` | Rerun the playbook with `--ask-become-pass`. See [SSH and sudo password prompts](#ssh-and-sudo-password-prompts). |
| Firewall rejects the active SSH client | Check the client address the VPS sees, including any VPN, NAT, or jump host. |
| Restic requires secure configuration files | Run `playbooks/backup-setup.yml` to provision the repository and credentials. See [Backup setup](docs/RECOVERY.md#set-up-the-repository). |

### SSH and sudo password prompts

If verification reports `Missing sudo password`, SSH login succeeded and the remote account needs a password for sudo. Enter that password at the `BECOME password` prompt.

```sh
ansible-playbook playbooks/verify.yml --ask-become-pass
```

If you also sign in to SSH with a password, use both prompts.

```sh
ansible-playbook playbooks/verify.yml --ask-pass --ask-become-pass
```

[Docker and K3s setup](docs/INFRASTRUCTURE.md) · [Playbook and role layout](docs/ARCHITECTURE.md) · [Test on a disposable VPS or local Debian VM](docs/VALIDATION.md)

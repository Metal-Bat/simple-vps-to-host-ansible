# Validate changes

Run the controller checks from the repository root. [Mise](https://mise.jdx.dev/) uses the existing `uv` on your `PATH` to install the pinned Ansible Core and ansible-lint versions from PyPI. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) first if `uv --version` fails. uv uses Python 3.14 for both tools and can download it if needed. CI installs uv from PyPI before running the same Mise tasks. [Mise PyPI backend](https://mise.jdx.dev/dev-tools/backends/pypi.html)

```sh
uv --version
mise trust
mise install
mise run check
```

If Mise previously installed these tools with a different Python version, run `mise install --force pypi:ansible-core pypi:ansible-lint` to rebuild their environments.

`mise run lint` runs ansible-lint on the playbooks, roles, and checks. `mise run check` also loads the example inventory and validates its settings and platform on the controller. CI runs the same task. Neither task needs a VPS or a local `hosts` file.

With system Ansible and ansible-lint, use an inventory copied from `hosts.example` or your existing `hosts` file.

```sh
ansible-inventory --list >/dev/null
ansible-lint playbooks/ roles/ checks/
ansible-playbook checks/inventory.yml
```

## Test on a disposable Debian 13 host

Use a spare VPS or a local Debian VM. Run the playbooks against the guest over SSH to test the firewall and login behavior.

1. Copy `hosts.example` to `hosts-lab`, set the guest address and platform, and pass `-i hosts-lab` to each command. Confirm SSH and console access.
2. Run preflight, site, and verify in that order. Open a fresh SSH connection before disconnecting the original one.
3. Run the site playbook again. Investigate unexpected changes, failed systemd units, or conflicting firewall rules.
4. Test SSH from the allowed network, then test from an external network that should be blocked. Confirm the public ports match what you intended and the VPS health and audit timers run.
5. If you enable Restic, run a manual backup and restore a snapshot into an isolated directory before relying on it.

`playbooks/verify.yml` reports a pass or fail per reachable host and lists the checks that failed. It checks systemd services and timers, enabled security controls, and any enabled container runtimes. Use `playbooks/verify-server.yml` or `playbooks/verify-security.yml` to run a single set of checks. When scheduled backups are enabled, complete the first successful backup before expecting a pass. Set `vps_backup_max_age_hours` in `hosts` to match your backup schedule and recovery target.

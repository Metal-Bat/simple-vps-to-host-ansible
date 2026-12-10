# Configure SSH and host security

## Change local settings

Edit `vps.vars` in your root-level `hosts` file. Copy [`hosts.example`](../hosts.example) first if needed. Use normal YAML values such as `true`, `null`, and `[80, 443]`. A setting under an individual host overrides the shared value.

| Purpose | Settings |
| --- | --- |
| SSH access | `ansible_user`, `ansible_ssh_private_key_file`, `ssh_port`, and the management CIDRs |
| Public services | `firewall_tcp_ports`, a YAML list such as `[80, 443]` |
| Updates | `security_updates_enabled` |
| Auditing | `vps_audit_enabled`, `vps_audit_calendar`, and `vps_auditd_enabled` |
| Backups | `vps_backup_enabled`, `vps_backup_calendar`, `vps_backup_check_calendar`, and `vps_backup_max_age_hours` |

OpenSSH uses its configured identities when no private key path is set. The default IPv4 management CIDR allows SSH from any IPv4 address. Limit it to your real management network after confirming how your VPS sees your connection. IPv6 SSH requires an explicit IPv6 management CIDR. Keep the provider firewall configured as an independent layer.

## Use an OpenSSH host alias

If `ssh dex` works from your controller, set `ansible_host: dex` in `hosts` so OpenSSH uses the `Host dex` entry in `~/.ssh/config`. That entry can supply the hostname, identity, and jump host. Run `ssh -G dex` to see the effective settings. Ansible’s inventory user and port override the alias, so match them to the values shown by `ssh -G dex`.

For example, if the alias uses `deploy` on port `2233`, merge these settings into your existing `hosts` file.

```yaml
vps:
  hosts:
    vps-01:
      ansible_host: dex
      ansible_user: deploy
      ansible_port: 2233
      ansible_ssh_private_key_file: ''
  vars:
    ssh_port: 2233
```

The empty key path clears the shared inventory key for this host and lets OpenSSH use its configured identities or SSH agent. Keep `ssh_port` aligned with the current connection port on the first run. The playbooks use it to configure SSH and firewall policy on the VPS.

From the same terminal where you run Ansible, test a fresh key-based connection and then run preflight.

```sh
ssh -o BatchMode=yes -o ControlPath=none dex true
ansible-playbook playbooks/preflight.yml --limit vps-01
```

If your private key needs a passphrase, load it into your SSH agent with `ssh-add /path/to/private-key` before testing. For key-based SSH with password-protected sudo, use `--ask-become-pass` on playbooks that use sudo. If the server requires an SSH login password, use `--ask-pass` for that password. Confirm key-based login before applying SSH hardening, which disables password login. [SSH and sudo password prompts](../README.md#ssh-and-sudo-password-prompts)

## Switch to a named sudo user

1. While your current login still works, set `vps_admin_user` and `vps_admin_public_key_file` in `hosts`. Use the path to your public key on the controller.
2. Run `ansible-playbook playbooks/server.yml` to create the account. The role installs the public key and grants passwordless sudo for key-authenticated administration.
3. In a separate session, log in with the new user and run `sudo -n true`. Then set `ansible_user` to that user and `ssh_permit_root_login: false`.
4. Run `ansible-playbook playbooks/harden.yml`, then `ansible-playbook playbooks/verify-security.yml`. Keep your working SSH session open until a new connection succeeds.

## Change the SSH port

1. Open both ports in the provider firewall. Set `ssh_port` to the new port and `ssh_transition_port` to the old one. Keep the current inventory connection port and run `ansible-playbook playbooks/harden.yml`.
2. From a new terminal, connect on the new port and verify sudo. Set `ansible_port` on the host in inventory to the new port.
3. Run preflight on that new connection. Set `ssh_transition_port: null`, run the hardening playbook again, verify a new SSH session, and then remove the old provider firewall rule.

The hardening role validates the complete SSH configuration before reloading it. Port changes require the regular `ssh.service` when socket activation would otherwise control the port. Use the provider console if a configuration change interrupts access.

## Apply to an existing VPS

Check existing listeners, firewall tables, and services before running hardening. The firewall role refuses to proceed with UFW active and blocks forwarded traffic. Review any existing routing, container networking, or older firewall deployment separately. Automated security updates leave reboot timing to you.

## Check exposure before going live

- Allow SSH from your management network in both the provider firewall and `hosts`. Confirm a fresh login succeeds from that network before closing your current session.
- From an external network, check which ports are reachable over IPv4 and IPv6 when available. Pay particular attention to Docker published ports and the K3s API on TCP 6443. Limit management ports to trusted networks. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
- After a reboot, run verification again. If you enabled Restic, restore a snapshot and account for application data and volumes in your backup plan. [Recovery guide](RECOVERY.md)

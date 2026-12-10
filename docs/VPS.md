# VPS operations

## Services and timers

The full site playbook installs or configures these units on Debian 13.

| Default | Unit | Role on the VPS |
| --- | --- | --- |
| SSH | `ssh.service` | Remote administration with key-only authentication |
| Firewall | `vps-host-firewall.service` | Loads this project’s nftables rules |
| Login protection | `fail2ban.service` | Bans repeated SSH authentication failures |
| Application confinement | `apparmor.service` | Loads AppArmor policy where supported by the kernel |
| Time synchronization | `chrony.service` | Maintains system time |
| Journal retention | `systemd-journald.service` | Existing system journal with configured disk and retention limits |
| Log rotation | `logrotate.timer` and `logrotate.service` | Rotates file logs |
| Package updates | `apt-daily.timer`, `apt-daily-upgrade.timer` and their services | Refresh package metadata and apply Debian security updates without unattended reboots |
| Host checks | `vps-health.timer` and `vps-health.service` | Logs resource use and reboot status every 15 minutes |
| Security audit | `vps-audit.timer` and `vps-audit.service` | Runs Lynis weekly |

Optional units are `auditd.service` for kernel auditing, `fstrim.timer` and `fstrim.service` for periodic filesystem discard, and the `vps-backup` and `vps-backup-check` services and timers for Restic. The Restic units are installed with the other maintenance units. Their timers start after you enable backups and configure the repository. Smartmontools is an optional package for on-demand diagnostics. Its daemon stays disabled.

Debian packages also ship their own units. OpenSSH includes `ssh.socket`, nftables includes `nftables.service`, and unattended-upgrades includes `unattended-upgrades.service`. The default admin package list includes Sysstat and its collection, rotation, and summary timers. The playbook leaves Sysstat scheduling to Debian. [OpenSSH](https://packages.debian.org/trixie/amd64/openssh-server/filelist) · [nftables](https://packages.debian.org/trixie/amd64/nftables/filelist) · [Unattended upgrades](https://packages.debian.org/trixie/all/unattended-upgrades/filelist) · [Sysstat](https://packages.debian.org/trixie/amd64/sysstat/filelist)

Needrestart is an apt hook that reports which services need a restart. Lynis and Restic run as scheduled jobs. The baseline also installs terminal tools such as tmux, ripgrep, btop, and ncdu. To skip the extra tools, set `vps_admin_tools_enabled: false` in `hosts`. Set `vps_timezone` there to change the default from UTC.

Optional container services are `docker.service` and `containerd.service` for Docker, and `k3s.service` for Kubernetes. Automatic Restic cleanup uses `vps-backup-retention.timer` and `vps-backup-retention.service`. [Container infrastructure](INFRASTRUCTURE.md) · [Backup retention](RECOVERY.md#expire-older-snapshots-automatically)

## Terminal toolkit

These commands run in your SSH session on the VPS. The packages are listed in `vps_admin_packages` in `hosts.example`. On an existing inventory, add the packages you want to `hosts`, then run `ansible-playbook playbooks/server.yml` on your controller.

| Task | Command on the VPS |
| --- | --- |
| Read the managed SSH configuration with line numbers | `batcat -n /etc/ssh/sshd_config.d/00-vps-host.conf` |
| Find `.conf` files under `/etc/ssh` | `fdfind -e conf . /etc/ssh` |
| Find which processes own listening TCP ports | `sudo lsof -nP -iTCP -sTCP:LISTEN` |
| Find what is using disk space under `/var` | `sudo ncdu /var` |
| Follow the health-check log | `sudo journalctl -fu vps-health.service` |

On Debian, the `bat` package provides `batcat` and `fd-find` provides `fdfind`. [Debian bat package](https://packages.debian.org/trixie/amd64/bat/filelist) · [Debian fdfind manual](https://manpages.debian.org/trixie/fd-find/fdfind.1.en.html) · [Debian lsof package](https://packages.debian.org/trixie/lsof)

## Check the host

On the controller:

```sh
ansible-playbook playbooks/verify.yml
ansible-playbook playbooks/audit.yml
```

On the VPS:

```sh
sudo systemctl --failed
sudo systemctl list-timers 'vps-*'
sudo journalctl -u vps-health.service -n 25
sudo journalctl -u vps-audit.service -n 25
```

Health checks record load, memory, disk usage, inode usage, and reboot requests. The verification playbook also checks backup age when backups are enabled. Reports stay in the local journal. Lynis writes detailed findings to `/var/log/lynis-report.dat`. Review the findings and plan changes based on what the host does.

After changing a timer or its policy, run `ansible-playbook playbooks/maintenance.yml`. Use the [backup guide](RECOVERY.md) before enabling the Restic timer.

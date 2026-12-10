# How the playbooks fit together

Start at [site.yml](../playbooks/site.yml). It requests preflight, then configures one VPS at a time. The entry playbooks describe operations such as preparing a host, applying firewall policy, or running a backup. The selected platform role carries out the OS-specific work.

```mermaid
flowchart LR
    Hosts["hosts<br/>Distribution, release, policy"] --> Playbooks["Playbooks<br/>Preflight, setup, verify"]
    Playbooks --> Dispatch["Select platform role"]
    Dispatch --> Debian["Debian 13 implementation"]
    Debian --> Roles["Baseline, firewall, security, maintenance"]
```

## Inventory and platform selection

Copy [hosts.example](../hosts.example) to `hosts`. Put host addresses and per-host overrides under `vps.hosts`, and shared settings under `vps.vars`. The two platform settings are `vps_distribution` and `vps_distribution_major_version`. An existing inventory without those keys uses Debian 13, the original project target.

[The platform task](../playbooks/tasks/operate.yml) loads the role named for the distribution. For example, `Debian` selects [`vps_platform_debian`](../roles/vps_platform_debian/tasks/main.yml). The role checks that it supports the requested release and compares it with the running OS. Its preparation task checks `/etc/os-release` before using the package manager, including on hosts that lack Python.

## Debian implementation

| Component | Role | What it owns |
| --- | --- | --- |
| Baseline | [`vps_baseline`](../roles/vps_baseline/tasks/main.yml) | Debian packages, clock, timezone, log rotation, optional sudo user and optional auditd |
| Firewall | [`host_firewall`](../roles/host_firewall/tasks/main.yml) | Management access checks and nftables rules applied before SSH changes |
| Security | [`security`](../roles/security/tasks/main.yml) | Debian unattended upgrades, AppArmor, validated SSH configuration, and Fail2ban |
| Maintenance | [`vps_maintenance`](../roles/vps_maintenance/tasks/main.yml) | Health and audit timers, optional Restic backup, and the units that run them |
| Containers | [`vps_containers_debian`](../roles/vps_containers_debian/tasks/main.yml) | Debian Docker packages, K3s binary and service, and container forwarding |

Debian 13 is the implemented and supported platform. To add another distribution, create a matching `vps_platform_<distribution>` role. Give it the same operations as the Debian role, validate its releases and OS facts, and choose its own package, firewall, and service implementations. Add a disposable-host test for the new platform before documenting support. [Ansible sample setup](https://docs.ansible.com/projects/ansible/latest/tips_tricks/sample_setup.html)

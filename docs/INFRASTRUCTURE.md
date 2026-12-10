# Install container infrastructure

The Debian platform can manage Docker Engine with Compose, single-node K3s, or both. Enable the components you want under `vps.vars` in `hosts`.

```yaml
vps_docker_enabled: true
vps_k3s_enabled: true
vps_k3s_version: 'v1.35.11+k3s1'
```

The full baseline installs both selected runtimes. To install the runtimes and apply their firewall rules on their own, run the infrastructure playbook from your controller. Keep your current SSH session open while it applies the firewall. Add `--ask-become-pass` if sudo requires a password. If you connect through an alias in `~/.ssh/config`, use the same alias in your inventory. [Use an OpenSSH host alias](SECURITY.md#use-an-openssh-host-alias)

```sh
ansible-playbook playbooks/infra.yml
```

Use a Debian 13 VPS with systemd. The K3s role supports amd64 and arm64 and checks that swap is disabled. Plan capacity for the components and workloads before enabling both. The Docker role installs Debian's Engine, CLI, and Compose packages, waits for the daemon, and checks that Compose is available. K3s uses its own containerd and verifies the binary against the upstream release checksum. The playbook waits for the Kubernetes API and node to become ready. [Debian Docker Engine](https://packages.debian.org/trixie/docker.io) · [Debian Compose](https://packages.debian.org/trixie/docker-compose) · [K3s requirements](https://docs.k3s.io/installation/requirements)

## Check the runtimes on the VPS

```sh
sudo docker info
sudo docker compose version
sudo k3s kubectl get nodes
```

K3s starts with Traefik and ServiceLB disabled. Use `vps_k3s_disable` in `hosts` to choose which packaged components to disable. The kubeconfig is root-only at `/etc/rancher/k3s/k3s.yaml`. The role also installs a `kubectl` link to K3s when `/usr/local/bin/kubectl` is free. Use the VPS SSH session to run cluster commands. The project takes ownership only of a new or previously project-managed K3s installation.

The managed firewall permits forwarding from the selected runtimes' standard bridge interfaces. Published inbound TCP ports still require an entry in `firewall_tcp_ports`. The K3s API and kubelet ports are reachable from the local pod bridge. For custom bridge names, routing, or multi-node Kubernetes, review the firewall requirements for that deployment. [Docker firewall behavior](https://docs.docker.com/engine/network/packet-filtering-firewalls/) · [K3s network requirements](https://docs.k3s.io/installation/requirements)

## Validate before running workloads

On a disposable VPS, check container DNS and outbound networking, confirm that a chosen public port is reachable while unlisted ports are blocked, and reboot to confirm both runtimes and the firewall come back. If you enable both runtimes on one VPS, run these checks for both. Back up workload volumes and K3s state separately from the configuration backup in this project.

# Networking

The nftables rules manage an input and forward chain on a standalone VPS. Loopback, established connections, DHCP replies and ICMP are permitted. SSH is limited to the configured management ranges. Set `firewall_tcp_ports` in the local INI only for services you intend to expose. The separate provider firewall should allow the same traffic.

For existing firewalls or hosts that forward traffic, inspect the rules and confirm the correct design before applying this role. For SSH port changes and connection recovery, follow the [security guide](SECURITY.md).

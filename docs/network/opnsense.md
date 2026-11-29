# OPNsense firewall

## Hardware

- CPU: Intel i3-7100 
- RAM: 1x8GB 2666MHz
- Storage: 250GB NVMe SSD

## Software
- OPNSense: OPNsense 26.7.8_2-amd64
- OS: FreeBSD 15.1-RELEASE-p6

## IP Table

10.0.0.1 - 10.0.0.20: Network devices
10.0.0.21 - 10.0.0.99: Proxmox nodes, CTs and VMs
10.0.0.100 - 10.0.0.149: Servers
10.0.0.150 - 10.0.0.199: DHCP

| Hostname      | IPv4 Address  |
| opnsense      | 10.0.0.1      |
| hp1810        | 10.0.0.2      |
| deco-s7       | 10.0.0.3      |
| nas           | 10.0.0.21     |
| immich        | 10.0.0.22     |
| tailscale     | 10.0.0.23     |
| test          | 10.0.0.24     |
| bitwarden     | 10.0.0.25     |
| plane-tracker | 10.0.0.26     |
| pve           | 10.0.0.99     |
| fr24-feeder   | 10.0.0.100    |
| ground-station| 10.0.0.101    |
| prometheus    | 10.0.0.102    |

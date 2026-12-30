# OPNsense firewall

## Hardware

- CPU: Intel i3-7100 
- RAM: 1x8GB 2666MHz
- Storage: 250GB NVMe SSD

## Software
- OPNSense: OPNsense 26.7.8_2-amd64
- OS: FreeBSD 15.1-RELEASE-p6

## IP Table

10.0.0.255 - Network devices
10.0.10.255 - End devices
10.0.20.2 - 10.0.20.99 - Servers
10.0.20.100 - 10.0.20.254 - VMs & CTs

| Hostname      | IPv4 Address  |
| opnsense      | 10.0.0.1      |
| deco-s7       | 10.0.10.2     | 
| prometheus    | 10.0.20.3     |
| fr24-feeder   | 10.0.20.4     |
| nas           | 10.0.20.100   |
| immich        | 10.0.20.101   |
| tailscale     | 10.0.20.102   |
| rustdesk      | 10.0.20.103   |
| plane-tracker | 10.0.20.105   | 

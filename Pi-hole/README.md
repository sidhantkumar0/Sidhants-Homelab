# Pi-hole

Pi-hole runs on the same Raspberry Pi as the Tailscale router (pi-router, 192.168.20.100). It does DNS for the house, blocks ads and trackers, and gives every homelab service a real name instead of an IP address.

## Setup

- Runs on pi-router (192.168.20.100), eth0
- Upstream DNS: Cloudflare, with DNSSEC
- Blocklist: StevenBlack
- Query logging: on
- Privacy mode: 0 (show everything)
- Admin page: http://192.168.20.100/admin

## Local DNS

Custom names are set in Pi-hole Local DNS, so services are reached by name:

- pi-server1 to pi-server4: 192.168.20.101 to 192.168.20.104
- pi-router: 192.168.20.100
- proxmox: 192.168.20.105
- core-switch: 192.168.10.30
- grafana, headlamp, trilium, pihole, homer

So Grafana is just grafana, Headlamp is just headlamp, Homer is just homer. No numbers to remember.

## Tailscale clients

The Pi-hole interface is set to Permit all origins, so my phone and laptop can query it over Tailscale too. That means the names work when I am away from home as well.

Note: the Tailscale DNS nameserver step is still pending, so Tailscale clients query Pi-hole directly for now.

## Blog post

https://sidhantkumar0.github.io/2026-12-02/tailscale-pihole-homer

# Tailscale Subnet Router

A dedicated Raspberry Pi 4 (1GB RAM) that acts as a Tailscale subnet router for the homelab, so my phone and laptop can reach the lab network from anywhere without an SSH tunnel.

## Hardware

- Raspberry Pi 4, 1GB RAM
- Hostname: pi-router
- Static IP: 192.168.20.100
- Tailscale IP: 100.118.23.37

## What it does

Before this, Tailscale ran on pi-server1. That only let me SSH to pi-server1, and then I had to set up an SSH tunnel every time I wanted to open Headlamp or Grafana. It only worked from my laptop.

The dedicated router Pi advertises my two homelab subnets to Tailscale:

- 192.168.10.0/24 (management VLAN)
- 192.168.20.0/24 (server VLAN)

Once the routes are approved in the Tailscale admin console, my phone and laptop just open the real LAN addresses and they load. No tunnel, no extra steps.

## Setup

- Tailscale 1.104.7
- IP forwarding enabled
- Routes approved in the Tailscale admin console (Subnets section shows both as Approved)
- pi-server1 Tailscale logged out and removed from the admin console, so the router Pi is the only entry point

## Verification

Ping test from my laptop over Tailscale:

- 192.168.20.101 (pi-server1): replies, 0% loss
- 192.168.20.103 (pi-server3): replies, 0% loss

Phone test: iPhone loads Grafana and the other dashboards over Tailscale through pi-router.

192.168.0.0/24 (the TP-Link router network) is not advertised.

## Blog post

https://sidhantkumar0.github.io/2026-12-02/tailscale-pihole-homer

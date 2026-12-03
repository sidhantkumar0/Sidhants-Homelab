# Homer Dashboard

Homer is a single page with links to everything in the homelab. I open one address and I am where I need to be. It is quick and easy, and it uses almost no resources, so it costs the cluster nothing to run.

## Setup

- Runs on the K3s cluster (not Homarr, which was too heavy for the Pis)
- NodePort 31080
- Address: http://192.168.20.103:31080
- Pi-hole Local DNS has homer pointing to 192.168.20.103, so http://homer:31080 works too

## Config

The config lives in a ConfigMap called homer-config in the homer namespace. Edit the services there, re-apply it, and restart the Homer deployment to pick up changes.

```bash
sudo kubectl get configmap homer-config -n homer -o yaml
sudo kubectl apply -f homer-config-new.yaml
sudo kubectl rollout restart deployment -n homer
```

## Layout

Reorganized Dec 2, 2026 into three sections:

**Kubernetes**
- Headlamp: cluster UI, pi-server3
- Grafana: monitoring dashboards

**Services**
- Trilium: notes
- Pi-hole: DNS and ad blocking
- Immich: photos
- AI Chat: Open WebUI, local LLM

**Servers**
- Proxmox: server, 192.168.20.105
- TrueNAS: storage, 192.168.20.108
- Homelab-Controller: VLAN 10 management, 192.168.10.101

## Blog post

https://sidhantkumar0.github.io/2026-12-02/tailscale-pihole-homer

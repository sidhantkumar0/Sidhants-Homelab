# TrueNAS and Immich

The home photo NAS. TrueNAS SCALE in a Proxmox VM, Immich for browsing, albums, and phone backup.

## The VM

- VM 107 `truenas`, TrueNAS SCALE
- Static 192.168.20.108, gateway 192.168.20.1, DNS 8.8.8.8 and 1.1.1.1
- Pool `photos`, 1.82 TiB, single disk stripe on the 2 TB WD Red, no redundancy
- Dataset `photos/immich` at /mnt/photos/immich

## Immich

- Immich App v3.4.2, port 30041, http://192.168.20.108:30041
- One admin account, family members later, each with a separate library
- Albums rebuilt by hand: Family Photos 517, India Bhakti Trip 177, USA Trip 263, New York 2025 250
- Mobile app auto backup for new photos, WiFi only
- Google Takeout was a one time manual upload, about 105 GB

## Backup

- Seagate 1.8 TB exFAT drive at /mnt/seagate-backup
- Script `/home/truenas_admin/backup-photos.sh`, plain rsync copy, no delete, so files stay readable JPG and MP4 on any laptop
- Runs daily at midnight from a TrueNAS cron job, "Immich photos backup to Seagate"

[Blog post](https://sidhantkumar0.github.io/2026-12-03/my-photos-live-at-home-now-truenas-and-immich)

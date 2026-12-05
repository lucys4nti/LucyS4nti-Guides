# Self-Hosted Google & Notion Alternatives

> Take back control of photos (Immich), cloud drive (Nextcloud), and team docs (Outline)  
> **Video Keyword:** `SELFHOST` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/20-SELFHOST.pdf)**

---

## Why This Matters
Cloud subscriptions steadily creep upward as your photo library and docs grow—and your data remains subject to changing pricing, account lockouts, or third-party scanning policies. Modern Docker stacks let a single mini-PC or NAS run fast, mobile-friendly alternatives at home.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Immich** | Replaces Google Photos | `Free / AGPL` | Native iOS/Android auto-backup, timeline & local AI face search |
| **Nextcloud** | Replaces Google Drive + Cal | `Free / AGPL` | Files, shared links, contacts, calendar & Collabora docs |
| **Outline** | Replaces Notion / Confluence | `Free / BSL-OSS` | Instant multiplayer markdown wiki with clean search |

## Verified Links & Repositories
- **[Immich](https://github.com/immich-app/immich)** — Self-hosted photo & video management with mobile backup
- **[Nextcloud](https://github.com/nextcloud/server)** — Private productivity & cloud file storage platform
- **[Outline](https://github.com/outline/outline)** — Fast, modern collaborative knowledge base

## Step-by-Step Quickstart
1. **Start with Immich on an old mini-PC or NAS:** Use the official `docker-compose.yml` from Immich releases and point `UPLOAD_LOCATION` to your largest drive.
2. **Access securely via Tailscale or WireGuard:** Avoid opening home ports publicly at first—connect from your phone back to Immich over a private VPN mesh.
3. **Follow the 3-2-1 Backup Rule BEFORE deleting cloud copies:** 3 copies, 2 different media, 1 offsite encrypted backup (e.g., `restic` to Backblaze B2 or a friend's NAS).
4. **Add Nextcloud or Outline once backups are tested:** Test restoring a backup at least once before trusting any homelab with irreplaceable files.

## Commands & Config Snippet
```bash
# Official Immich quick setup + encrypted offsite backup via restic:
mkdir -p ./immich-app && cd ./immich-app
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
docker compose up -d
```

## Common Pitfalls to Avoid
- **Avoid — Self-hosting with ZERO backups:** RAID is NOT a backup! If lightning, ransomware, or a bad `rm -rf` hits one box without offsite encrypted snapshots, your photos are gone.
- **Avoid — Exposing Immich without HTTPS/auth:** Always place public endpoints behind Caddy/Traefik TLS + strong passwords.
- **Avoid — Running ML indexing on weak SD cards:** Put Docker databases and Postgres volumes on an SSD, never a Raspberry Pi SD card.

## 30-Second Audit Checklist
- [ ] Implement 3-2-1 encrypted offsite backups before deleting Google Photos.
- [ ] Keep Postgres/Redis volumes on SSD storage.
- [ ] Use WireGuard/Tailscale for private remote access without port forwarding.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

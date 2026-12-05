# Day-1 Docker Homelab Stack (Compose Ready)

> Manage stacks (Portainer), automate HTTPS (Caddy), and get instant outage alerts (Uptime Kuma)  
> **Video Keyword:** `DOCKER` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/22-DOCKER.pdf)**

---

## Why This Matters
Deploying containers manually with random flags and plain HTTP ports quickly turns into an unmaintainable mess. Starting every server with a clean reverse proxy, visual stack manager, and uptime alerting saves hours of debugging later.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Portainer CE** | Visual Docker stack & log UI | `Free / Zlib` | Inspect container stats, logs, exec shells & Compose stacks |
| **Caddy** | Automatic HTTPS reverse proxy | `Free / Apache 2` | Auto-provisions & renews Let's Encrypt TLS in 3 lines |
| **Uptime Kuma** | Self-hosted status & alerts | `Free / MIT` | HTTP/TCP/Docker/SSL expiry checks -> 90+ alert integrations |

## Verified Links & Repositories
- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** — Sleek self-hosted uptime monitoring dashboard
- **[Caddy](https://github.com/caddyserver/caddy)** — Fast reverse proxy with automatic HTTPS out of the box
- **[Portainer](https://github.com/portainer/portainer)** — Container & Compose management web interface

## Step-by-Step Quickstart
1. **Create a shared Docker bridge network:** Run `docker network create proxy` so Caddy routes cleanly to containers by service name without exposing internal ports.
2. **Deploy Portainer + Uptime Kuma bound locally:** Never expose Portainer's admin port directly to the public internet—proxy via Caddy or VPN.
3. **Write a 6-line `Caddyfile`:** Map `status.yourdomain.com -> reverse_proxy uptime-kuma:3001` and Caddy handles TLS certificates automatically.
4. **Configure SSL expiry + Discord/Telegram alerts:** Set Uptime Kuma to ping your critical services every 60 seconds and alert on certificate expiry < 14 days.

## Commands & Config Snippet
```bash
# Starter Day-1 docker-compose.yml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports: ["80:80", "443:443", "443:443/udp"]
    volumes: ["./Caddyfile:/etc/caddy/Caddyfile", "caddy_data:/data"]
  uptime-kuma:
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    ports: ["127.0.0.1:3001:3001"]
    volumes: ["uptime_data:/app/data"]
volumes: { caddy_data: {}, uptime_data: {} }
```

## Common Pitfalls to Avoid
- **Avoid — Exposing Portainer port `9443` publicly:** Admin panels with Docker socket access should ONLY be reachable over WireGuard/Tailscale or strict IP allowlists.
- **Avoid — Using `:latest` without backups:** Pin major versions (`louislam/uptime-kuma:1`) and back up named Docker volumes before upgrading.
- **Avoid — Forgetting `restart: unless-stopped`:** Always include restart policies so containers come right back up after a server reboot.

## 30-Second Audit Checklist
- [ ] Bind internal Docker ports to `127.0.0.1` or internal proxy networks.
- [ ] Let Caddy handle TLS certificates automatically (TCP+UDP 443).
- [ ] Add `restart: unless-stopped` on every core infrastructure service.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

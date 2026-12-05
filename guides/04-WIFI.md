# Public Wi-Fi & WireGuard Travel Lockdown

> Defeat Evil Twin hotspots, ARP spoofing, and plain DNS snooping on the road  
> **Video Keyword:** `WIFI` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/04-WIFI.pdf)**

---

## Why This Matters
Even though most websites use HTTPS today, public Wi-Fi routers and Evil Twin fake hotspots can still observe unencrypted DNS queries (revealing every domain you visit), downgrade legacy HTTP redirects, or attempt captive-portal phishing pages.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Plain Public Wi-Fi** | Zero travel protection | `High Risk` | ISP/hotspot sees DNS queries & local LAN hosts |
| **HTTPS-Only + DoH DNS** | Quick 30s browser hardening | `Medium` | Encrypts DNS & blocks unencrypted HTTP downgrades |
| **Self-Hosted WireGuard** | Full device tunnel | `Best` | Encrypts all TCP/UDP traffic to your own router or VPS |

## Verified Links & Repositories
- **[WireGuard Official](https://www.wireguard.com)** — Modern, lightweight, audited VPN protocol with tiny codebase
- **[wg-easy (Docker WireGuard UI)](https://github.com/wg-easy/wg-easy)** — Deploy a personal WireGuard server + QR code client manager in 2 minutes

## Step-by-Step Quickstart
1. **Enable HTTPS-Only Mode everywhere:** Turn on HTTPS-Only in Chrome, Brave, or Firefox so plain HTTP pages trigger an explicit warning.
2. **Disable Wi-Fi auto-join:** Turn off 'Auto-join' for open networks and forget airport/hotel SSIDs immediately after leaving.
3. **Deploy wg-easy on a $5 VPS or home Pi:** Generate QR codes for your phone and laptop so one tap tunnels all traffic safely.
4. **Enable 'On-Demand' VPN on mobile:** Set WireGuard on iOS/Android to auto-connect whenever you leave home Wi-Fi onto untrusted cellular/public networks.

## Commands & Config Snippet
```bash
# Self-host WireGuard + Web UI in 1 Docker Compose file:
services:
  wg-easy:
    image: ghcr.io/wg-easy/wg-easy:latest
    environment:
      - WG_HOST=vpn.yourdomain.com
      - PASSWORD_HASH=$2a$12$REPLACE_WITH_BCRYPT_HASH
    ports:
      - "51820:51820/udp"
      - "127.0.0.1:51821:51821/tcp"
    cap_add: [NET_ADMIN, SYS_MODULE]
    restart: unless-stopped
```

## Common Pitfalls to Avoid
- **Avoid — Using sketchy 'free VPN' apps:** Many free ad-supported VPNs monetize by logging and selling your traffic—prefer self-hosted WireGuard or audited providers.
- **Avoid — Captive portal chicken-and-egg:** Airport login pages may fail while VPN is active: pause WireGuard briefly to pass the portal, then reconnect immediately.
- **Avoid — Leaving LAN file-sharing open:** Set public Wi-Fi profiles in Windows to 'Public' (not 'Private') so SMB/file discovery stays blocked.

## 30-Second Audit Checklist
- [ ] Enable 'HTTPS-Only Mode' in Chrome, Firefox, or Brave settings.
- [ ] Disable auto-connect to open Wi-Fi networks on phone and laptop.
- [ ] Spin up WireGuard on a small VPS or home router before traveling.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

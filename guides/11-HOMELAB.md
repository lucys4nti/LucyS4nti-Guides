# Top 3 Self-Hosted Homelab Security Tools

> Layer DNS blocking (Pi-hole), crowd-sourced IPS (CrowdSec), and SIEM/XDR (Wazuh)  
> **Video Keyword:** `HOMELAB` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/11-HOMELAB.pdf)**

---

## Why This Matters
The moment you expose a port on a homelab or rent a VPS, automated scanners probe SSH, WordPress, and Docker ports within seconds. Combining DNS sinkholing, collaborative IP banning, and endpoint/log monitoring gives small homelabs enterprise-grade visibility for $0 in licensing.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Pi-hole** | Layer: Home Network DNS | `Free / EUPL` | Blocks tracking, ads & known malicious domains network-wide |
| **CrowdSec** | Layer: Public IPS / Firewall | `Free / MIT` | Bans brute-force & scanner IPs using shared community intel |
| **Wazuh** | Layer: Host SIEM & XDR | `Free / GPL` | Detects rootkits, file tampering, CVEs & suspicious logins |

## Verified Links & Repositories
- **[Pi-hole](https://github.com/pi-hole/pi-hole)** — Network-wide DNS sinkhole for every device on your LAN
- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** — Modern collaborative intrusion prevention replacing basic Fail2Ban
- **[Wazuh](https://github.com/wazuh/wazuh)** — Open-source SIEM, log analyzer, and endpoint CVE/integrity monitor

## Step-by-Step Quickstart
1. **Deploy Pi-hole on LAN first:** Run Pi-hole on a Raspberry Pi or Proxmox LXC and set it as your router's DHCP DNS server (pointing upstream to Quad9 9.9.9.9).
2. **Install CrowdSec on every public VPS:** Install the CrowdSec engine + firewall bouncer so SSH and Nginx/Caddy logs trigger automatic IP bans.
3. **Connect SSH via keys only:** Disable password SSH logins (`PasswordAuthentication no`) so brute-force bots fail by design.
4. **Add Wazuh when scaling past 2+ servers:** Spin up the Wazuh Docker single-node stack to centralize alerts, CVE audits, and sudo logs.

## Commands & Config Snippet
```bash
# 1. Install Pi-hole on Debian/Ubuntu/Raspberry Pi OS
curl -sSL https://install.pi-hole.net | bash

# 2. Install CrowdSec + Linux Firewall Bouncer
curl -s https://install.crowdsec.net | sudo sh
sudo apt install -y crowdsec crowdsec-firewall-bouncer-iptables
sudo cscli metrics
```

## Common Pitfalls to Avoid
- **Avoid — Exposing Pi-hole port 53 to the public internet:** Never port-forward DNS (53) to WAN—that turns your home into an open DNS amplification reflector!
- **Avoid — Locking yourself out with firewall bouncers:** Always whitelist your home/VPN IP in CrowdSec config before turning on strict ban rules.
- **Avoid — Running Wazuh on tiny 1GB RAM VPS:** Wazuh Indexer needs at least 4GB RAM; use Pi-hole + CrowdSec on ultra-tiny 1GB nodes.

## 30-Second Audit Checklist
- [ ] Point router DHCP DNS to Pi-hole (never expose port 53 to WAN).
- [ ] Install CrowdSec + firewall bouncer on any public VPS.
- [ ] Disable SSH password authentication and enforce Ed25519 keys.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

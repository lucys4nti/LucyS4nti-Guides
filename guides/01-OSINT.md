# Top 3 Free OSINT Tools — Self-Audit Field Guide

> Audit your own public digital footprint using ethical open-source intelligence  
> **Video Keyword:** `OSINT` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/01-OSINT.pdf)**

---

## Why This Matters
Attackers rarely start with zero-day exploits—they start with public OSINT. Old forgotten forum accounts reuse passwords from leaked databases, personal domains expose staging subdomains, and misconfigured home routers or VPS boxes leave SSH, Redis, or databases open to the entire internet on Shodan.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Sherlock** | Username footprint audit | `Free / MIT` | Checks 400+ social platforms from one CLI handle |
| **SpiderFoot** | Full domain & IP recon | `Free / OSS` | 200+ automated modules correlating DNS, emails & leaks |
| **Shodan** | Exposed ports & IoT banners | `Free tier / Web` | Indexes public servers, cameras, and open services globally |

## Verified Links & Repositories
- **[Sherlock](https://github.com/sherlock-project/sherlock)** — Find public social profiles matching a username across 400+ sites
- **[SpiderFoot](https://github.com/smicallef/spiderfoot)** — Automated recon across domains, IPs, emails, and public leaks
- **[Shodan](https://www.shodan.io)** — Search engine for internet-facing servers, open ports, and service banners

## Step-by-Step Quickstart
1. **Audit your handles with Sherlock:** Run Sherlock on every username you have used over the last 10 years to discover forgotten accounts.
2. **Delete or lock legacy accounts:** Close unused profiles, remove old bios/emails, and rotate any reused passwords found there.
3. **Inspect your public IP on Shodan:** Look up your home IP and every VPS IP on shodan.io to confirm only intended ports (like 443 or WireGuard UDP) appear.
4. **Run authorized SpiderFoot checks:** Only on domains you own, launch a passive SpiderFoot scan to review exposed subdomains and TXT/MX records.

## Commands & Config Snippet
```bash
# 1. Sherlock: audit your own username
pip install sherlock-project
sherlock your_username_here --print-found

# 2. Shodan CLI: inspect your own public IP surface
pip install shodan
curl -s https://api.ipify.org
shodan host YOUR_PUBLIC_IP

# 3. SpiderFoot local Web UI (Docker)
docker run -p 5001:5001 spiderfoot/spiderfoot
```

## Common Pitfalls to Avoid
- **Avoid — Scanning unauthorized targets:** Passive lookup of public indexes is normal, but active scanning against third-party systems without permission can violate laws.
- **Avoid — False positives on common handles:** Generic usernames match unrelated people on social sites—always verify before acting.
- **Avoid — Leaving staging servers public:** Dev dashboards on port 3000/8080/9000 are indexed on Shodan within hours—bind them to localhost or VPN.

## 30-Second Audit Checklist
- [ ] Run Sherlock on your own handle to close forgotten legacy accounts.
- [ ] Check your public home/VPS IP on Shodan to confirm no admin ports (22, 3389, 5432) are exposed.
- [ ] Only run SpiderFoot scans against domains and assets you explicitly own.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

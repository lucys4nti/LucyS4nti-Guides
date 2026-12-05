# Encrypted DNS (DoH/DoT) & Speed Field Guide

> Stop ISP DNS logging and block malware domains with Quad9 (9.9.9.9) & Cloudflare (1.1.1.1)  
> **Video Keyword:** `DNS` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/19-DNS.pdf)**

---

## Why This Matters
Traditional DNS sends every domain name you visit in plain unencrypted UDP packets on port 53. That means your ISP, hotel Wi-Fi, or coffee-shop router sees every domain lookup—and ISP resolvers are frequently slower to cache or inject redirect ads on typos.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Default ISP DNS (UDP 53)** | Unencrypted, often slow | `Default` | Logged by ISP/Wi-Fi; zero malware domain filtering |
| **Cloudflare (`1.1.1.1`)** | Raw speed & privacy | `Free (DoH/DoT)` | Ultra-low anycast latency worldwide; audited no-log policy |
| **Quad9 (`9.9.9.9`)** | Security-first filtering | `Free Non-Profit` | Blocks known malware, C2 & phishing domains at DNS layer |

## Verified Links & Repositories
- **[Quad9 (9.9.9.9)](https://www.quad9.net)** — Swiss non-profit encrypted DNS with threat-intel blocking
- **[Cloudflare 1.1.1.1](https://1.1.1.1)** — Fast privacy-focused public DNS resolver supporting DoH & DoT

## Step-by-Step Quickstart
1. **Benchmark from your own location:** Test response times from your home network with `nslookup` or `dig` to compare ISP vs `1.1.1.1` vs `9.9.9.9`.
2. **Enable Secure DNS in your browser:** Open Browser Settings -> Security -> Use Secure DNS -> select Quad9 or Cloudflare (DoH over HTTPS port 443).
3. **Set DNS at router or OS level:** Configure primary `9.9.9.9` / secondary `1.1.1.1` on your router DHCP so phones and smart TVs benefit too.
4. **Pair with Pi-hole if you run a homelab:** Point Pi-hole upstream to Quad9 or Unbound for ad + tracker + malware protection.

## Commands & Config Snippet
```bash
# Compare resolution speed from your machine:
nslookup github.com 9.9.9.9
nslookup github.com 1.1.1.1

# Windows PowerShell: flush local DNS cache after changing settings
ipconfig /flushdns
```

## Common Pitfalls to Avoid
- **Avoid — Captive portals breaking with strict DoH:** Hotel/airport Wi-Fi login pages sometimes require plain local DNS for 10 seconds—keep a toggle ready if login stalls.
- **Avoid — VPN DNS leaks:** Make sure your WireGuard/VPN config specifies its own DNS (`DNS = 9.9.9.9`) so queries don't leak to local Wi-Fi.
- **Avoid — Using `1.1.1.2` vs `1.1.1.1` confusion:** Cloudflare also offers `1.1.1.2` if you want Cloudflare speed WITH malware blocking.

## 30-Second Audit Checklist
- [ ] Pick Quad9 (`9.9.9.9`) for security filtering or Cloudflare (`1.1.1.1`) for raw speed.
- [ ] Enable 'Use Secure DNS (DoH)' in every browser.
- [ ] Update your router DHCP DNS so every device on Wi-Fi benefits.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

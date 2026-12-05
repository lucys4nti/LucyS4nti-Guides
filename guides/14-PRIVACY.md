# Minimalist Browser Hardening Guide

> Block malvertising, isolate site cookies, and shrink browser fingerprint bloat  
> **Video Keyword:** `PRIVACY` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/14-PRIVACY.pdf)**

---

## Why This Matters
Search ads are regularly abused for 'malvertising'—fake sponsored links impersonating OBS, GIMP, 7-Zip, or KeePass that serve infostealers. Meanwhile, installing 15 random 'privacy' extensions actually makes your browser fingerprint MORE unique and widens your attack surface.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **uBlock Origin** | Content & malvertising blocker | `Free / GPL` | Blocks malicious sponsored ad links, trackers & coinminers |
| **Multi-Account Containers** | Cookie & session isolation | `Free / MPL` | Separates Banking, Work, Shopping & Social cookie jars |
| **Privacy Badger** | Algorithmic tracker defense | `Free / GPL` | EFF tool that learns and blocks invisible cross-site trackers |

## Verified Links & Repositories
- **[uBlock Origin](https://github.com/gorhill/uBlock)** — Gold-standard lightweight, audited content & script blocker
- **[Firefox Multi-Account Containers](https://github.com/mozilla/multi-account-containers)** — Official Mozilla extension isolating cookies per container tab
- **[Privacy Badger](https://github.com/EFForg/privacybadger)** — EFF's open-source tracker blocker

## Step-by-Step Quickstart
1. **Audit & uninstall bloat extensions:** Remove coupon finders, PDF converters, and unverified dark-mode extensions—keep only 3–4 audited tools.
2. **Install uBlock Origin from official links:** Verify the exact publisher (`Raymond Hill / gorhill`)—never install copycat blockers.
3. **Set up 4 Firefox Containers:** Create Work, Banking, Shopping, and Social containers so social trackers never read your shopping or banking sessions.
4. **Enable HTTPS-Only + Encrypted DNS:** Turn on HTTPS-Only Mode and set DoH to Quad9 (`9.9.9.9`) in browser Network Settings.

## Commands & Config Snippet
```bash
# Safer software installs on Windows/macOS (skip sponsored search ads completely!):
winget install Mozilla.Firefox            # Windows
brew install --cask firefox               # macOS
```

## Common Pitfalls to Avoid
- **Avoid — Downloading fake software from Google Ad slots:** Even with an ad blocker, always double-check the domain before downloading installers (or use `winget` / `brew`!).
- **Avoid — Installing duplicate ad blockers:** Running 2+ blockers simultaneously breaks pages and slows down filtering—uBlock Origin alone is cleaner and faster.
- **Avoid — Using Manifest V3-crippled browsers unknowingly:** Firefox (or uBlock Origin Lite where MV3 is enforced) keeps full filtering reliability.

## 30-Second Audit Checklist
- [ ] Keep extensions minimal (uBlock Origin + Password Vault + Containers).
- [ ] Install uBlock Origin only via official links on github.com/gorhill/uBlock.
- [ ] Enable HTTPS-Only Mode and encrypted DNS-over-HTTPS.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

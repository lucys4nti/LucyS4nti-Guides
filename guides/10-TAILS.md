# Tails OS Bootable Privacy USB Field Guide

> Carry an amnesic, Tor-routed Linux desktop on a $10 USB stick  
> **Video Keyword:** `TAILS` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/10-TAILS.pdf)**

---

## Why This Matters
Even with VPNs and private browsing, your normal operating system writes swap files, browser caches, thumbnails, and DNS logs to your SSD. Tails OS boots completely from a USB stick into RAM, forces every network packet through Tor, never touches your internal drive, and wipes RAM on shutdown.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Incognito / Private Tab** | Hides local history only | `Basic` | ISP, OS temp files & trackers still operate normally |
| **Standard OS + VPN** | Daily encrypted browsing | `Strong` | Protects transit, but OS disk still stores artifacts |
| **Tails OS (Live USB)** | Maximum host amnesia | `Extreme` | Leaves zero trace on host SSD; all traffic routed via Tor |

## Verified Links & Repositories
- **[Tails OS Official](https://tails.net)** — Amnesic incognito live operating system routing all traffic through Tor
- **[OnionShare](https://github.com/onionshare/onionshare)** — Share files and host temporary dropboxes over Tor (built into Tails)

## Step-by-Step Quickstart
1. **Download & verify directly from tails.net:** Never use mirror sites. Use the built-in browser extension or OpenPGP check on tails.net/install.
2. **Flash onto a dedicated 8GB+ USB 3.0 drive:** Use balenaEtcher or Rufus to write the `.img` cleanly (warning: erases the USB drive).
3. **Boot via your BIOS/UEFI Boot Menu:** Restart your PC and tap F12/F11/Esc (or hold Option on Intel Mac) to select the USB drive.
4. **Keep Persistent Storage encrypted (optional):** Only enable Persistent Storage with a strong Diceware passphrase if you actually need files saved between boots.

## Commands & Config Snippet
```bash
# Official 4-step workflow:
1. Download .img from https://tails.net/install/
2. Verify signature directly on the Tails download page
3. Flash onto USB using balenaEtcher (https://etcher.balena.io/)
4. Boot from USB -> Shutdown unplugs -> 100% of RAM wiped
```

## Common Pitfalls to Avoid
- **Avoid — Logging into personal accounts over Tor:** Logging into your personal Gmail or Facebook inside Tails immediately ties your Tor session back to your real identity.
- **Avoid — Unverified USB images:** Always verify the cryptographic signature on tails.net before flashing.
- **Avoid — Expecting 4K streaming speeds:** Tor routes traffic through 3 encrypted relays for anonymity—it's designed for privacy, journalism, and research, not heavy downloads.

## 30-Second Audit Checklist
- [ ] Download ONLY from tails.net and verify the image signature.
- [ ] Use a dedicated 8GB+ USB 3.0 drive.
- [ ] Keep personal everyday accounts completely separate from Tails sessions.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

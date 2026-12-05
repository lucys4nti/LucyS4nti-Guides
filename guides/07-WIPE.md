# Safe Device Resale & Secure Wipe Playbook

> Why deleting files leaves recoverable blocks — and how full-disk encryption prevents leaks  
> **Video Keyword:** `WIPE` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/07-WIPE.pdf)**

---

## Why This Matters
Deleting a file or emptying the Recycle Bin only removes its directory entry; the raw data blocks stay intact until overwritten. Even worse, SSD wear-leveling moves blocks around behind the scenes, meaning single-file shredders often miss copies sitting in over-provisioned NAND flash.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Empty Recycle Bin** | Pointer removal only | `Unsafe` | Trivially recovered with free tools in 60 seconds |
| **Single-File Shredder** | Legacy HDD cleanup | `Partial on SSD` | Wear-leveling on NVMe/SSD leaves stale flash blocks |
| **Full-Disk Encryption + Crypto Erase** | Modern SSD/Laptop resale | `Gold Standard` | Destroying the encryption key renders 100% of flash unreadable |

## Verified Links & Repositories
- **[BleachBit](https://github.com/bleachbit/bleachbit)** — Open-source disk space cleaner & free-space wiper
- **[VeraCrypt](https://github.com/veracrypt/VeraCrypt)** — Open-source full-disk & encrypted container utility

## Step-by-Step Quickstart
1. **Encrypt from Day 1:** Turn on FileVault (macOS), BitLocker (Windows), or LUKS (Linux) the day you first set up a machine.
2. **Verify encryption status before wiping:** Check `manage-bde -status` (Windows) or `fdesetup status` (macOS) before selling.
3. **Sign out of activation locks:** Sign out of Apple Find My, Microsoft Account, and Google FRP so the next buyer isn't locked out.
4. **Use manufacturer Secure Erase or full reset:** Run OS 'Erase All Content and Settings' (macOS/iOS) or Windows Reset -> 'Remove everything' -> 'Clean data'.

## Commands & Config Snippet
```bash
# Windows (Admin PowerShell): verify BitLocker protection is ON
manage-bde -status

# macOS Terminal: verify FileVault status
fdesetup status

# Linux: verify LUKS encrypted block devices
lsblk -f | grep -i crypt
```

## Common Pitfalls to Avoid
- **Avoid — Selling an unencrypted SSD after 'quick format':** Quick format only rebuilds the filesystem table—old photos and documents remain recoverable.
- **Avoid — Excessive multi-pass wiping on SSDs:** 35-pass Gutmann wipes are obsolete and degrade SSD flash health unnecessarily; 1-pass zero or NVMe Secure Erase suffices.
- **Avoid — Forgetting browser profiles & SSH keys:** Always double-check `~/.ssh`, `~/.aws`, and browser profile folders if repurposing a drive internally.

## 30-Second Audit Checklist
- [ ] Encrypt every laptop/phone from day one (FileVault, BitLocker, or LUKS).
- [ ] For SSDs, use manufacturer NVMe Secure Erase or full-disk encryption key destruction.
- [ ] Sign out of Apple ID / Google / Microsoft Find My before factory resetting.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

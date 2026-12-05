# Malware Sandbox Inspection Field Guide

> Detonate suspicious files, macros, and links safely in cloud VMs before opening locally  
> **Video Keyword:** `SANDBOX` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/08-SANDBOX.pdf)**

---

## Why This Matters
Modern phishing payloads hide inside password-protected ZIPs, fake PDF invoices (`.pdf.exe` or `.lnk`), or macro-enabled Office files. Double-clicking them once can dump browser cookies and session tokens silently in seconds—whereas cloud sandboxes detonate them inside throwaway VMs and log every process and outbound domain.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **VirusTotal** | Instant hash & multi-AV triage | `Free tier` | Checks SHA-256 across 70+ AV engines + community rules |
| **Hybrid Analysis** | Automated VM behavior report | `Free tier` | Deep Falcon Sandbox trace of registry, APIs & dropped files |
| **Any.Run** | Interactive live browser VM | `Free tier` | Click & watch payloads execute in real time inside browser |

## Verified Links & Repositories
- **[VirusTotal](https://www.virustotal.com)** — Multi-engine static scan across 70+ AV scanners & URL reputation
- **[Any.Run](https://app.any.run)** — Interactive live browser VM to observe process trees & C2 beacons
- **[Hybrid Analysis](https://www.hybrid-analysis.com)** — Automated VM behavioral report powered by Falcon Sandbox

## Step-by-Step Quickstart
1. **Check the SHA-256 hash first:** Compute the file hash locally without running it and search ONLY the hash on VirusTotal—many known threats are already indexed.
2. **Show file extensions in OS:** Turn ON 'File name extensions' in Windows Explorer so `invoice.pdf.exe` can never disguise itself as a PDF.
3. **Detonate unknown artifacts in Any.Run:** Upload non-confidential suspicious files/URLs to Any.Run and watch for hidden PowerShell, curl, or odd DNS queries.
4. **Inspect contacted IPs & dropped files:** Even 0/70 AV detections can be brand-new malware if the sandbox shows it writing to Startup folders or beaconing to random IPs.

## Commands & Config Snippet
```bash
# Windows PowerShell: get SHA-256 hash safely without executing
Get-FileHash .\suspicious_attachment.zip -Algorithm SHA256

# macOS / Linux: get SHA-256 hash
sha256sum suspicious_attachment.zip

# Paste the 64-char hex hash into https://www.virustotal.com/gui/home/search
```

## Common Pitfalls to Avoid
- **Avoid — Uploading sensitive/private files:** Free public sandboxes share uploaded files with security researchers globally—NEVER upload private contracts, tax docs, or API keys.
- **Avoid — Trusting '0 detections' blindly:** Brand-new phishing URLs or fresh packers often read 0/70 on VirusTotal for the first hour—check behavior tabs too.
- **Avoid — Extracting suspicious archives on host:** Even opening a malformed archive can trigger vulnerabilities in outdated archive extractors; keep 7-Zip/WinRAR updated.

## 30-Second Audit Checklist
- [ ] Enable 'File name extensions' in Windows Explorer / macOS Finder.
- [ ] Search the local SHA-256 hash on VirusTotal before uploading anything.
- [ ] Upload ONLY untrusted public artifacts—never confidential documents.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

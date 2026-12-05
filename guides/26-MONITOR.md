# Pro System Diagnostics & Malware Hunt Guide

> Replace basic Task Manager with btop, Process Explorer (VirusTotal), and Autoruns  
> **Video Keyword:** `MONITOR` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/26-MONITOR.pdf)**

---

## Why This Matters
Default Task Manager hides parent-child process trees, unsigned binaries, and dozens of obscure Windows persistence locations (scheduled tasks, WMI filters, shell extensions). Sysinternals tools let you inspect everything running and check hashes live against VirusTotal.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **btop** | Cross-platform live TUI monitor | `Free / Apache 2` | Real-time per-core CPU, GPU, disk I/O & network graphs in terminal |
| **Process Explorer** | Deep Task Manager replacement | `Free (Microsoft)` | Parent process tree, DLLs, network sockets & 1-click VirusTotal check |
| **Sysinternals Autoruns** | Complete startup X-ray | `Free (Microsoft)` | Reveals every persistence hook + verifies cryptographic signatures |

## Verified Links & Repositories
- **[btop](https://github.com/aristocratos/btop)** — Sleek terminal resource monitor for Linux, macOS, and Windows
- **[Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer)** — Official Microsoft Sysinternals advanced process inspector
- **[Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)** — Most comprehensive Windows startup & persistence viewer

## Step-by-Step Quickstart
1. **Run Process Explorer with VirusTotal enabled:** Click Options -> VirusTotal.com -> Check VirusTotal.com to automatically scan hashes of every running EXE & DLL.
2. **Hide trusted Microsoft entries in Autoruns:** Open Autoruns as Admin -> Options -> Hide Microsoft Entries & Verify Code Signatures to spot weird third-party persistence instantly.
3. **Disable, don't delete first:** Uncheck suspicious non-essential startup bloatware first so you can re-enable safely if an app breaks.
4. **Use `btop` over SSH on servers:** Install `btop` on every Linux box to spot runaway Docker containers or memory leaks in 2 seconds.

## Commands & Config Snippet
```bash
# Quick install commands:
winget install aristocratos.btop4win        # Windows btop
brew install btop                          # macOS btop
sudo apt install btop                      # Ubuntu / Debian

# Run Sysinternals directly from Microsoft Live URL (Windows):
# https://live.sysinternals.com/procexp.exe
# https://live.sysinternals.com/Autoruns.exe
```

## Common Pitfalls to Avoid
- **Avoid — Deleting critical driver entries in Autoruns:** Never delete unknown entries blindly—uncheck first and research the exact publisher & path.
- **Avoid — Downloading Sysinternals from random third-party sites:** Download ONLY from `learn.microsoft.com/sysinternals` or `live.sysinternals.com`.
- **Avoid — Ignoring parent-child chains:** Word or Excel spawning `powershell.exe` or `cmd.exe` in Process Explorer is a classic red flag.

## 30-Second Audit Checklist
- [ ] Enable VirusTotal hash checking inside Process Explorer.
- [ ] Enable 'Verify Code Signatures' + 'Hide Microsoft Entries' in Autoruns.
- [ ] Install `btop` on servers and dev machines for fast CLI diagnostics.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

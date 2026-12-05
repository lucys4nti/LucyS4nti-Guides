# NVMe SSD Speed & Health Playbook

> Why drives stall past 85% full (SLC cache exhaustion) and how to keep full NVMe performance  
> **Video Keyword:** `SSD` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/17-SSD.pdf)**

---

## Why This Matters
Consumer NVMe SSDs cheat physics using pseudo-SLC caching: they temporarily write incoming files as fast 1-bit-per-cell blocks, then flush them to dense 3-bit TLC or 4-bit QLC cells in the background. Once a drive passes ~85% capacity, that dynamic SLC cache shrinks dramatically and garbage collection stalls writes.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Healthy SSD (< 80% full)** | Full dynamic SLC cache | `3,000–7,000 MB/s` | Controller writes fast bursts and trims idle blocks cleanly |
| **Packed SSD (> 90% full)** | Cache exhausted + GC thrashing | `100–400 MB/s` | Severe stutters during video renders, installs & OS updates |
| **QLC DRAM-less SSD full** | Worst-case write cliff | `< 100 MB/s` | Direct QLC folding drops slower than spinning hard drives |

## Verified Links & Repositories
- **[CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/)** — Free Windows SMART wear-level, TBW & temperature monitor
- **[WizTree](https://diskanalyzer.com)** — Reads NTFS MFT directly to map disk hogs in ~2 seconds

## Step-by-Step Quickstart
1. **Keep 15–20% free capacity at all times:** On a 1TB SSD, treat ~800GB as your practical ceiling so SLC cache stays healthy.
2. **Verify OS TRIM is enabled:** TRIM tells the SSD controller which deleted OS blocks can be pre-erased in idle time.
3. **Sweep invisible dev/render caches monthly:** Use WizTree (`ncdu` on Linux/macOS) to clear stale `node_modules`, Docker layers, and video proxy caches.
4. **Watch SSD controller temperatures:** NVMe drives thermal-throttle above ~70–75°C; add a simple $5 M.2 heatsink if sustained copies slow down.

## Commands & Config Snippet
```bash
# Windows: check if TRIM is enabled (DisableDeleteNotify = 0 means ACTIVE)
fsutil behavior query DisableDeleteNotify

# Reclaim unused Docker disk space safely
docker system df
docker system prune -f

# Linux: check periodic TRIM service
systemctl status fstrim.timer
```

## Common Pitfalls to Avoid
- **Avoid — Running old HDD defrag tools on SSDs:** Never manually defragment flash SSDs—it burns write endurance for zero speed gain. Windows 'Optimize' automatically sends TRIM instead.
- **Avoid — Forgetting Docker buildx & image bloat:** `docker system df` often reveals 40–100GB of dangling images quietly eating your free space.
- **Avoid — Ignoring SMART 'Media Wearout' warnings:** Check SMART health once a quarter and always maintain automated backups.

## 30-Second Audit Checklist
- [ ] Keep at least 15–20% free space on OS and project NVMe drives.
- [ ] Clean old `node_modules`, Docker caches, and temp render files monthly.
- [ ] Verify TRIM is active on Windows, macOS, and Linux (`fstrim.timer`).

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

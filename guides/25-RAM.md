# Dual-Channel RAM & XMP/EXPO Tuning Guide

> Stop losing up to 50% memory bandwidth from single-stick layouts and default JEDEC speeds  
> **Video Keyword:** `RAM` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/25-RAM.pdf)**

---

## Why This Matters
Many prebuilt PCs ship with 1 single 16GB stick to save a few dollars, or buyers install RAM and forget to enable XMP/EXPO in BIOS. Running single-channel halves memory bus width (64-bit vs 128-bit), starving CPU cores, integrated GPUs, and local AI inference bandwidth.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **1×16GB (Single Channel)** | 64-bit memory bus | `50% Bandwidth` | Severe CPU & iGPU stutters; cuts local LLM tok/s |
| **2×8GB JEDEC (No XMP/EXPO)** | 128-bit, base clock | `~75% Speed` | DDR5 stuck at 4800 MT/s or DDR4 stuck at 2133 MT/s |
| **2×16GB Slots A2+B2 + XMP/EXPO** | 128-bit at full rated MT/s | `100% Optimal` | Maximum stability, lowest latency & peak throughput |

## Verified Links & Repositories
- **[CPU-Z (Free Diagnostics)](https://www.cpuid.com/softwares/cpu-z.html)** — Check the 'Memory' tab: verify Channel # = Dual (2x 64-bit) and DRAM Frequency

## Step-by-Step Quickstart
1. **Check your current layout in OS or CPU-Z:** Open Task Manager -> Performance -> Memory (check 'Slots used: 2 of 4') or CPU-Z Memory tab.
2. **Verify physical slots on 4-slot motherboards:** Install 2 sticks into slots A2 and B2 (usually slots 2 and 4 counting away from the CPU socket—verify in manual).
3. **Enable XMP (Intel) or EXPO/DOCP (AMD) in BIOS:** Reboot, enter BIOS (`Del` or `F2`), select Profile 1, save & reboot.
4. **Verify rated speed & stability:** Confirm `ConfiguredClockSpeed` matches your kit box (note: CPU-Z shows half of MT/s because DDR = Double Data Rate, e.g., 3000 MHz = 6000 MT/s).

## Commands & Config Snippet
```bash
# Windows PowerShell: see slot, capacity (bytes), and actual running speed (MT/s)
Get-CimInstance Win32_PhysicalMemory | Select-Object DeviceLocator, Capacity, ConfiguredClockSpeed

# Linux: inspect DIMM slots & configured speed
sudo dmidecode -t memory | grep -E "Size:|Configured Memory Speed:|Locator:"
```

## Common Pitfalls to Avoid
- **Avoid — Putting 2 sticks in adjacent slots A1+A2:** Adjacent slots run in Single Channel! Always skip a slot per your motherboard manual (usually A2 + B2).
- **Avoid — Expecting 4 sticks of fast DDR5 to hit peak XMP:** 4 sticks put heavy load on DDR5 memory controllers; 2×16GB or 2×32GB runs faster and far more reliably than 4×16GB.
- **Avoid — Mixing mismatched kits:** Different dies/timings often force fallback to slow base JEDEC speeds or cause crashes.

## 30-Second Audit Checklist
- [ ] Use matched pairs (2 sticks) in slots A2 + B2.
- [ ] Enable XMP / EXPO Profile 1 inside BIOS.
- [ ] Remember DDR reports half MHz in tools like CPU-Z (3200 MT/s = 1600 MHz).

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

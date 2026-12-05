# Home-Lab Port Scanning & Firewall Audit

> Fast 65,535-port discovery with RustScan piped cleanly into Nmap NSE scripts  
> **Video Keyword:** `NMAP` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/03-NMAP.pdf)**

---

## Why This Matters
Nmap scanning all 65,535 TCP ports thoroughly can take minutes per host. RustScan uses async Rust sockets to sweep all 65,535 ports in roughly 3 seconds, then automatically hands ONLY the discovered open ports to Nmap for deep service fingerprinting and NSE script checks.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **RustScan** | Ultra-fast full 65k port sweep | `Free / MIT` | Finds open ports in ~3s, auto-pipes to Nmap |
| **Nmap (-sV -sC)** | Service & version fingerprinting | `Free / NPSL` | Deep banner grabbing + 600+ NSE audit scripts |
| **ss -tulnp (local)** | Zero-network host socket check | `Built-in Linux` | Instant truth of every process listening on host |

## Verified Links & Repositories
- **[RustScan](https://github.com/bee-san/RustScan)** — The Modern Port Scanner: sweeps 65,535 ports fast and invokes Nmap
- **[Nmap Official](https://nmap.org)** — Industry-standard network mapper & NSE vulnerability script framework

## Step-by-Step Quickstart
1. **Check locally first with `ss`:** On the server itself, run `ss -tulnp` to see which ports bind to `0.0.0.0` (public) vs `127.0.0.1` (local only).
2. **Run RustScan from an external test box:** Scan your own VPS public IP with `rustscan -a YOUR_IP -- -sV` to see what the internet actually sees.
3. **Fix Docker UFW bypasses:** Remember Docker modifies iptables directly—binding `-p 5432:5432` exposes Postgres even if UFW blocks 5432! Use `-p 127.0.0.1:5432:5432`.
4. **Re-verify after firewall changes:** Re-run the scan after tightening UFW/iptables so only ports 80/443 (or VPN UDP) remain reachable.

## Commands & Config Snippet
```bash
# 1. Fast scan all 65,535 ports on your own lab host + detect versions
rustscan -a 192.168.1.50 --ulimit 5000 -- -sV -sC

# 2. Run RustScan via official Docker image (zero local install)
docker run -it --rm --name rustscan rustscan/rustscan:latest -a YOUR_SERVER_IP -- -sV

# 3. Check exact processes listening on Linux & Windows
ss -tulnp                      # Linux
netstat -ano | findstr LISTEN  # Windows PowerShell
```

## Common Pitfalls to Avoid
- **Avoid — Docker bypassing UFW firewalls:** Always bind internal container ports to `127.0.0.1:PORT:PORT` in `docker-compose.yml` so reverse proxies or VPNs control access.
- **Avoid — Aggressive `-b` batch size on weak routers:** Huge batch sizes can drop packets on home Wi-Fi routers—lower `--batch-size 500` if results look inconsistent.
- **Avoid — Scanning targets without permission:** Only run active port scans against IPs, homelabs, and cloud assets you own or are authorized to test.

## 30-Second Audit Checklist
- [ ] Never scan networks or servers you do not own or have written authorization to test.
- [ ] Audit both LAN and public VPS IPs after changing firewall rules.
- [ ] Bind Docker databases/admin UIs strictly to `127.0.0.1`.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

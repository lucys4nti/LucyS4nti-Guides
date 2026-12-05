# HTTP/3 & QUIC — System Design Field Guide

> How moving transport from TCP to UDP eliminated head-of-line blocking and mobile stalls  
> **Video Keyword:** `QUIC` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/21-QUIC.pdf)**

---

## Why This Matters
HTTP/2 multiplexed multiple files over a single TCP connection, which fixed HTTP/1.1 connection limits—but introduced a hidden flaw: because TCP enforces strict byte-stream ordering, losing ONE packet freezes ALL multiplexed files waiting behind it. HTTP/3 solves this at the transport layer.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **HTTP/1.1 (TCP)** | 1 request at a time per socket | `Legacy` | Requires 6+ parallel TCP sockets; slow TLS handshakes |
| **HTTP/2 (TCP)** | Multiplexed over 1 TCP stream | `Fast on clean LAN` | 1 dropped packet stalls ALL streams (TCP HOL blocking) |
| **HTTP/3 (QUIC / UDP)** | Independent encrypted streams | `Modern Web` | 0-RTT resume, stream isolation, seamless Wi-Fi <-> 5G handoff |

## Verified Links & Repositories
- **[Cloudflare HTTP/3 Guide](https://developers.cloudflare.com/http3/)** — Deep technical breakdown and testing steps for HTTP/3
- **[RFC 9000 (QUIC Spec)](https://datatracker.ietf.org/doc/html/rfc9000)** — Official IETF QUIC transport protocol specification

## Step-by-Step Quickstart
1. **Understand why UDP won:** TCP is baked into OS kernels, making evolution slow. Building QUIC in user-space over UDP let engineers embed TLS 1.3 and fast iteration.
2. **See 0-RTT in action:** Returning clients send encrypted HTTP request data in the very first flight—shaving 100–200ms off mobile page loads.
3. **Understand Connection Migration:** QUIC identifies connections by a 64-bit Connection ID rather than source IP+port—walking out your door from Wi-Fi to 5G keeps downloads alive.
4. **Enable HTTP/3 on Caddy / Nginx / Cloudflare:** Modern proxies like Caddy enable HTTP/3 automatically when UDP port 443 is open alongside TCP 443.

## Commands & Config Snippet
```bash
# Check if a domain serves HTTP/3 (using curl built with HTTP/3 support):
curl -I --http3 https://cloudflare.com

# Or inspect the `alt-svc: h3=":443"` response header on any server:
curl -sI https://caddyserver.com | grep -i alt-svc
```

## Common Pitfalls to Avoid
- **Avoid — Blocking UDP port 443 on firewalls:** If your server firewall allows only `443/tcp` and drops `443/udp`, clients silently fall back to HTTP/2 over TCP.
- **Avoid — Corporate networks throttling UDP:** Browsers race HTTP/3 and HTTP/2 ('Happy Eyeballs') so restricted enterprise Wi-Fi falls back cleanly.
- **Avoid — 0-RTT replay risk on non-idempotent APIs:** Only allow 0-RTT early data on safe idempotent `GET` requests, never `POST /transfer`.

## 30-Second Audit Checklist
- [ ] Open BOTH `443/tcp` and `443/udp` when enabling HTTP/3 on edge proxies.
- [ ] Remember HTTP/2 suffers TCP head-of-line blocking; HTTP/3 isolates streams.
- [ ] Connection IDs let mobile users roam from Wi-Fi to 5G without dropping sockets.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

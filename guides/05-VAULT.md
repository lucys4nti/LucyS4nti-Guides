# Zero-Knowledge Password Vaults & Vaultwarden

> Migrate off browser password managers into Bitwarden, KeePassXC, or Vaultwarden  
> **Video Keyword:** `VAULT` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/05-VAULT.pdf)**

---

## Why This Matters
Infostealer malware targets predictable browser profile folders (`Login Data` in Chrome/Edge) to extract saved passwords and session cookies in milliseconds. Dedicated zero-knowledge vaults encrypt entries with a separate master key and lock automatically.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **KeePassXC** | 100% offline local database | `Free / GPL` | Zero cloud exposure; pair with hardware key + Syncthing |
| **Bitwarden** | Best managed cloud OSS | `Free / Audited` | Seamless sync across phone, browser, and passkeys |
| **Vaultwarden** | Self-hosted homelab server | `Free / AGPL` | Tiny Rust server (~30MB RAM) compatible with Bitwarden apps |

## Verified Links & Repositories
- **[Bitwarden Clients](https://github.com/bitwarden/clients)** — Audited open-source password & passkey manager
- **[KeePassXC](https://github.com/keepassxreboot/keepassxc)** — Local cross-platform encrypted KDBX password database
- **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** — Lightweight Rust server implementing the Bitwarden API

## Step-by-Step Quickstart
1. **Export browser passwords cleanly:** Export Chrome/Edge saved logins to CSV, import directly into Bitwarden or KeePassXC.
2. **Purge browser storage immediately:** Delete all saved passwords in browser settings, turn off 'Offer to save passwords', and securely wipe the temporary CSV.
3. **Set a 4-word Diceware master key:** Use a strong memorable passphrase for your vault + enable TOTP/Passkey 2FA on the vault itself.
4. **Automate Vaultwarden backups:** If self-hosting Vaultwarden, back up `/vw-data/db.sqlite3` daily via `sqlite3 .backup` encrypted offsite.

## Commands & Config Snippet
```bash
# Production-safe Vaultwarden + Caddy HTTPS docker-compose.yml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    restart: unless-stopped
    environment:
      - SIGNUPS_ALLOWED=false
      - DOMAIN=https://vault.yourdomain.com
    volumes:
      - ./vw-data:/data
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    command: caddy reverse-proxy --from vault.yourdomain.com --to vaultwarden:80
```

## Common Pitfalls to Avoid
- **Avoid — Leaving the exported CSV in Downloads:** That CSV is plaintext! Delete it permanently and empty trash immediately after importing.
- **Avoid — Exposing Vaultwarden over plain HTTP:** Bitwarden Web Crypto API refuses to work without HTTPS—always terminate TLS via Caddy or Cloudflare Tunnel.
- **Avoid — Disabling signups forgotten on public Vaultwarden:** Set `SIGNUPS_ALLOWED=false` in `.env` right after creating your own account!

## 30-Second Audit Checklist
- [ ] Export passwords from browser, import into Bitwarden/KeePassXC, and delete CSV.
- [ ] Disable browser password saving and purge existing browser entries.
- [ ] Set `SIGNUPS_ALLOWED=false` after registering on self-hosted Vaultwarden.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

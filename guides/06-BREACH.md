# Breach Audit & Email Alias Isolation Kit

> Discover exposed credentials and stop credential stuffing across accounts  
> **Video Keyword:** `BREACH` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/06-BREACH.pdf)**

---

## Why This Matters
When a small forum or e-commerce store gets hacked, attackers dump millions of email-password pairs online. Automated credential-stuffing bots immediately test those exact pairs against Gmail, PayPal, Steam, Netflix, and banking portals.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Have I Been Pwned** | Breach lookup & domain alerts | `Free` | Check if your email/domain appeared in public dumps |
| **SimpleLogin** | Unlimited email aliases | `Free tier / OSS` | Unique alias per site; disable any noisy/leaked alias in 1 click |
| **Bitwarden / KeePassXC** | Unique passwords per alias | `Free / OSS` | Ensures 1 breach never compromises any second account |

## Verified Links & Repositories
- **[Have I Been Pwned](https://haveibeenpwned.com)** — Verify if your email or domain appeared in known public data breaches
- **[SimpleLogin](https://github.com/simple-login/app)** — Open-source email alias service integrated with Proton

## Step-by-Step Quickstart
1. **Check every email address on HIBP:** Enter old and current emails on haveibeenpwned.com and enable free breach notifications.
2. **Rotate exposed & reused passwords:** Any password that ever appeared in a breach—or was used on 2+ sites—must be replaced with a unique 20-char password.
3. **Create unique aliases going forward:** Use SimpleLogin aliases (`shop.x8k1@aleeas.com`) for newsletters, SaaS trials, and stores.
4. **Kill compromised aliases instantly:** If a store starts spamming or gets breached, toggle that single alias OFF without changing your real inbox.

## Commands & Config Snippet
```bash
# Quick 10-minute Breach Response Routine:
1. Audit emails     -> https://haveibeenpwned.com
2. Rotate passwords -> 20-char random via Bitwarden / KeePassXC
3. Check active sessions -> Sign out of all unknown devices on Google/GitHub
4. Add Passkey/TOTP -> Lock down primary inbox first
```

## Common Pitfalls to Avoid
- **Avoid — Changing only the last digit of a password:** Bots test `Pass123!` -> `Pass124!` automatically. Always generate truly random passwords per site.
- **Avoid — Using your primary recovery email on random forums:** Keep your real Gmail/Proton address strictly for banking, tax, and recovery—use aliases everywhere else.
- **Avoid — Paying sketchy 'dark web monitoring' upsells:** Have I Been Pwned provides the industry-standard breach index completely free.

## 30-Second Audit Checklist
- [ ] Search all active and legacy emails on haveibeenpwned.com.
- [ ] Replace every reused password with a unique vault-generated password.
- [ ] Route new sign-ups through unique SimpleLogin aliases.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

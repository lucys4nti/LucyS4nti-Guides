# Account Lockdown Playbook (Ditch SMS 2FA)

> Eliminate SIM-swapping risk with TOTP apps, FIDO2 Passkeys, and carrier locks  
> **Video Keyword:** `PASSKEY` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/02-PASSKEY.pdf)**

---

## Why This Matters
SMS text codes travel over legacy telecom signaling and depend on mobile carrier support agents. In a SIM-swap attack, criminals socially engineer your carrier into transferring your phone number to their SIM card—instantly capturing every SMS 2FA code for your email, banking, and password resets.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **SMS 2FA** | Legacy fallback only | `Vulnerable` | Defeated by SIM swapping & SS7 interception |
| **Authenticator App (TOTP)** | Everyday accounts | `Strong` | 6-digit codes stored locally/encrypted (no carrier link) |
| **FIDO2 Passkey / YubiKey** | Email, bank, GitHub, cloud | `Phishing-Proof` | Cryptographically bound to the real domain origin |

## Verified Links & Repositories
- **[Ente Auth (Open-Source TOTP)](https://ente.io/auth/)** — End-to-end encrypted 2FA app with offline export & desktop/mobile sync
- **[Bitwarden (Passwords + Passkeys)](https://bitwarden.com)** — Open-source password & passkey manager
- **[Passkeys Directory](https://passkeys.directory)** — Check which major services support passwordless FIDO2 passkeys

## Step-by-Step Quickstart
1. **Lock your SIM / carrier account:** Open your mobile carrier settings and enable Number Lock / Port-Out PIN so your number cannot be moved without an extra PIN.
2. **Upgrade primary email first:** Your email resets everything else. Remove SMS 2FA on Gmail/Proton/Outlook and add an Authenticator app + at least two Passkeys.
3. **Migrate TOTP secrets safely:** Use Ente Auth (open-source, E2E encrypted) instead of unencrypted authenticator apps locked to one phone.
4. **Store emergency recovery codes offline:** Print or store 2FA backup recovery codes inside an encrypted drive or physical safe—never in plaintext cloud notes.

## Commands & Config Snippet
```bash
# Priority Upgrade Order (Top to Bottom):
1. Primary Email (Gmail / Proton / iCloud / Outlook)
2. Password Manager Vault (Bitwarden / 1Password)
3. Domain Registrar & DNS (Cloudflare / Namecheap) -> stops domain hijacking!
4. GitHub / AWS / Cloud Consoles -> prevents supply-chain or billing abuse
5. Banking, Fintech & Crypto exchanges
```

## Common Pitfalls to Avoid
- **Avoid — Keeping SMS enabled as a 'backup':** If SMS remains enabled as a fallback option, attackers simply click 'Use another method -> Text me' and bypass your app!
- **Avoid — Single point of failure:** Always register two hardware keys or a synced passkey + printed recovery codes in case you lose your phone.
- **Avoid — Storing TOTP inside the same vault without 2FA:** Protect your password vault itself with a strong Diceware passphrase + separate hardware key or separate TOTP.

## 30-Second Audit Checklist
- [ ] Call or open your mobile carrier app and enable a Port-Out Lock / SIM PIN.
- [ ] Upgrade your primary email from SMS 2FA to an Authenticator app + Passkey.
- [ ] Store recovery backup codes offline, never in unencrypted notes.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

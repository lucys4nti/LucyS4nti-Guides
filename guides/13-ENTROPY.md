# Password Entropy & Diceware Math Guide

> Why 8-character 'complex' passwords crack quickly — and how 5 random words scale exponentially  
> **Video Keyword:** `ENTROPY` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/13-ENTROPY.pdf)**

---

## Why This Matters
High-end GPU cracking rigs running Hashcat test tens of billions of fast hashes per second and prioritize leaked patterns, keyboard walks (`Qwerty123!`), and common letter swaps (`P@ssw0rd`). Short 'complex' human passwords fall fast, whereas adding true random length multiplies the search space exponentially.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **8-char human ('P@ssw0rd')** | ~8 chars, predictable rules | `Weak` | Cracked rapidly by rule-based GPU dictionary attacks |
| **4-word Diceware (7,776^4)** | ~51.7 bits entropy | `Good` | Easy to type & remember; great with rate-limited logins |
| **5–6 word Diceware / 20-char random** | 64–130+ bits entropy | `Unbreakable` | Impractical to brute-force even against massive GPU clusters |

## Verified Links & Repositories
- **[EFF Diceware Wordlists](https://www.eff.org/dice)** — Official EFF 7,776-word list crafted to avoid obscure or confusing words
- **[Bitwarden Passphrase Generator](https://bitwarden.com/password-generator/)** — Generate true CSPRNG passphrases and random passwords in one click

## Step-by-Step Quickstart
1. **Pick 5 random words from EFF's Diceware list:** Roll physical dice or use your password manager's built-in Diceware generator (5 words = ~64.6 bits of entropy).
2. **Use passphrases ONLY for things you type by hand:** Device unlock PIN/password, Bitwarden master key, and disk encryption (LUKS/FileVault).
3. **Use 20+ char random strings everywhere else:** Let your password vault auto-generate & autofill unique 20-character passwords for every website.
4. **Never reuse a master passphrase on any website:** Your vault master key must exist in ONE place only: your own memory (+ offline emergency sheet).

## Commands & Config Snippet
```bash
# Generate a cryptographically random 24-character password in Python:
python -c "import secrets, string; chars=string.ascii_letters+string.digits+'!@#$%^&*'; print(''.join(secrets.choice(chars) for _ in range(24)))"

# Or check EFF's official 5-dice wordlist: https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt
```

## Common Pitfalls to Avoid
- **Avoid — Picking 'random' words from your own head:** Human brains pick correlated words ('coffee-morning-desk-laptop')—that cuts entropy dramatically. Always use real randomness.
- **Avoid — Short 3-word passphrases on offline hashes:** For offline encrypted files (BitLocker/PDFs/ZIPs), use 5–6 random words so offline brute-force has zero chance.
- **Avoid — Forgetting separator symbols:** Adding a random separator + 1 number (`orbit-velvet-7-lantern-quartz-signal`) adds extra spacing cleanly.

## 30-Second Audit Checklist
- [ ] Use 5–6 random Diceware words for master keys and disk encryption.
- [ ] Never invent 'random' words manually—use dice or a CSPRNG generator.
- [ ] Give every website a unique 20+ character vault-generated password.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

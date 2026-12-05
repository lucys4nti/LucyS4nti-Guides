# Homograph & Lookalike Phishing Defense

> How Unicode Punycode tricks human eyes — and why Passkeys make it obsolete  
> **Video Keyword:** `PHISHING` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/09-PHISHING.pdf)**

---

## Why This Matters
Internationalized Domain Names (IDNs) allow Unicode characters so non-English websites work worldwide. Attackers abuse visually identical characters (like Cyrillic 'а' U+0430 instead of Latin 'a' U+0061) to register fake domains that look indistinguishable to human eyes in emails or chats.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Visual URL reading** | Unreliable against IDNs | `Weak` | Human eyes cannot distinguish Latin 'a' vs Cyrillic 'а' |
| **Punycode (`xn--`) check** | Browser address bar defense | `Strong` | Exposes non-ASCII lookalike domains as `xn--...` |
| **Password Manager / Passkey** | Cryptographic origin check | `Best` | Zero autofill & zero passkey signature on fake domains |

## Verified Links & Repositories
- **[PhishTank](https://phishtank.org)** — Community-verified database to report and check phishing URLs
- **[Mozilla IDN Display Algorithm](https://wiki.mozilla.org/IDN_Display_Algorithm)** — How browsers detect mixed-script homographs and render xn-- Punycode

## Step-by-Step Quickstart
1. **Never trust a login link inside an email/SMS:** If an alert says 'Your account is suspended', open a fresh tab and go to your saved bookmark directly.
2. **Rely on Password Manager autofill:** Never manually copy-paste your password into a page where Bitwarden/1Password refuses to offer your saved login.
3. **Enable FIDO2 Passkeys on critical accounts:** Passkeys verify the exact TLS origin cryptographically—making lookalike phishing mathematically impossible.
4. **Inspect suspicious links with Punycode:** Paste questionable URLs into a plain text bar or Python `idna` check before clicking.

## Commands & Config Snippet
```bash
# Check how any suspicious domain actually resolves in Punycode:
python -c "print('аррӏе.com'.encode('idna').decode())"
# -> xn--pple-43d7b3c.com

# Inspect redirect destination safely without executing browser JS:
curl -ILs -o /dev/null -w "%{url_effective}\n" "https://short.link/example"
```

## Common Pitfalls to Avoid
- **Avoid — Copy-pasting passwords manually:** Manually overriding a password manager that 'refused to autofill' is the #1 way smart users still fall for phishing.
- **Avoid — Subdomain spoofing (`login.bank.evil.com`):** Always read the domain immediately to the LEFT of the first single `/` (e.g. `evil.com`).
- **Avoid — URL shorteners hiding destinations:** Expand `bit.ly` / `tinyurl` links via a link expander or curl `-I` before opening in a browser.

## 30-Second Audit Checklist
- [ ] If your password manager doesn't suggest your saved login, STOP — check the real domain.
- [ ] Enable FIDO2 Passkeys wherever available.
- [ ] Always visit banks and cloud consoles via your own bookmarks.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

# DevSecOps Guide: Stop API Key Leaks on GitHub

> Block leaked AWS, OpenAI, and Stripe keys BEFORE git push with Gitleaks & TruffleHog  
> **Video Keyword:** `SECRETS` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/15-SECRETS.pdf)**

---

## Why This Matters
Automated scrapers monitor GitHub's public event stream continuously. The moment you push a `.env` file or hardcoded API key—even if you force-push or delete the file 30 seconds later—bots have already scraped the commit diff and spun up crypto-mining GPUs or drained API credits.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Gitleaks** | Fast pre-commit & CI scanner | `Free / MIT` | Scans staged diffs in milliseconds before `git commit` finishes |
| **TruffleHog** | Deep history & live verification | `Free / AGPL` | Checks 800+ secret types and verifies if leaked keys are still active |
| **GitHub Push Protection** | Server-side repo guardrail | `Free on public` | Blocks known partner secret formats right at `git push` |

## Verified Links & Repositories
- **[Gitleaks](https://github.com/gitleaks/gitleaks)** — Fast SAST secret scanner for git commits, history, and pre-commit hooks
- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** — Find and verify leaked credentials across git repos, S3, and filesystems

## Step-by-Step Quickstart
1. **Verify `.gitignore` includes `.env*`:** Add `.env`, `.env.local`, `*.pem`, and `secrets/` to `.gitignore` on day 1; commit only `.env.example`.
2. **Scan existing commit history:** Run `gitleaks detect --source . -v` to make sure old commits don't hide forgotten keys.
3. **Install pre-commit + Gitleaks hook:** Wire Gitleaks locally so every `git commit` checks staged lines before creating a commit.
4. **Enable GitHub Secret Scanning:** Turn on GitHub Push Protection under Repo -> Settings -> Code Security & Analysis.

## Commands & Config Snippet
```bash
# 1. Scan full repo history right now
gitleaks detect --source . --verbose

# 2. .pre-commit-config.yaml (run: pre-commit install)
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2
    hooks:
      - id: gitleaks

# 3. Emergency: check if any tracked file is named .env
git ls-files | grep -i "\.env"
```

## Common Pitfalls to Avoid
- **Avoid — Thinking `git rm .env` erases the secret:** The old commit still holds the secret! If a key ever hit a remote repo, REVOKE & ROTATE it first, then rewrite history.
- **Avoid — Committing frontend `VITE_` / `NEXT_PUBLIC_` keys:** Never put private API keys in `NEXT_PUBLIC_` or `VITE_` env vars—those get bundled straight into public browser JS!
- **Avoid — Ignoring test fixtures:** Keep fake dummy keys (`sk-test-placeholder-0000`) clearly marked so real keys never sneak into unit tests.

## 30-Second Audit Checklist
- [ ] Keep secrets strictly in `.env` listed inside `.gitignore`.
- [ ] If a key ever hit GitHub, REVOKE & ROTATE it immediately.
- [ ] Install Gitleaks in local pre-commit AND GitHub Actions CI.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

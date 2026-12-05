# Top 3 Self-Hosted Automation Platforms

> Replace expensive Zapier per-task bills with n8n, Windmill, and Activepieces  
> **Video Keyword:** `AUTOMATE` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/30-AUTOMATE.pdf)**

---

## Why This Matters
Cloud automation tools charge steep per-task pricing the moment your workflows poll webhooks, enrich leads, or run AI agents at scale. Self-hosting on a $5 VPS or homelab removes artificial task caps and keeps API credentials and customer data on your own infrastructure.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **n8n** | Visual + AI agent workflows | `Fair-Code / Self-Host` | 400+ integrations, custom JS/Python nodes & native LLM loops |
| **Windmill** | Code-first dev automation | `Free / AGPL` | Turns Python, TypeScript, Go & SQL scripts into scheduled flows + UIs |
| **Activepieces** | Clean no-code Zapier clone | `Free / MIT` | Super intuitive UI, TypeScript pieces & built-in AI steps |

## Verified Links & Repositories
- **[n8n](https://github.com/n8n-io/n8n)** — Visual workflow automation with custom code & AI agent nodes
- **[Windmill](https://github.com/windmill-labs/windmill)** — Developer platform turning scripts into workflows & internal dashboards
- **[Activepieces](https://github.com/activepieces/activepieces)** — Clean open-source MIT no-code automation builder

## Step-by-Step Quickstart
1. **Test locally in 60 seconds with Docker:** Spin up n8n or Activepieces locally on `localhost` before paying for any VPS.
2. **Put webhooks behind Caddy HTTPS:** SaaS webhooks (Stripe, Telegram, GitHub) require valid HTTPS endpoints—configure Caddy + `WEBHOOK_URL`.
3. **Add error-handling notifications:** Connect a global Error Trigger workflow to Discord/Slack/email so silent failures get caught immediately.
4. **Back up credentials & `N8N_ENCRYPTION_KEY`:** Save your encryption key in Bitwarden! Without it, restored workflow database backups cannot decrypt stored API keys.

## Commands & Config Snippet
```bash
# Production-ready n8n + Postgres + Caddy starter snippet:
docker run -d --restart unless-stopped \
  --name n8n -p 127.0.0.1:5678:5678 \
  -e N8N_ENCRYPTION_KEY="REPLACE_WITH_LONG_RANDOM_SECRET" \
  -e WEBHOOK_URL="https://n8n.yourdomain.com/" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

## Common Pitfalls to Avoid
- **Avoid — Losing `N8N_ENCRYPTION_KEY`:** Back up `.env` and `N8N_ENCRYPTION_KEY` separately—without that key, backed-up credentials become unreadable.
- **Avoid — Exposing unauthenticated webhook endpoints:** Always validate HMAC webhook signatures or secret header tokens on public triggers.
- **Avoid — Infinite self-trigger loops:** Be careful when automating Slack/email/Notion updates that trigger the exact same webhook again!

## 30-Second Audit Checklist
- [ ] Pick Activepieces for no-code simplicity, Windmill for code-first scripts, n8n for visual AI agents.
- [ ] Back up BOTH your database volume AND `N8N_ENCRYPTION_KEY`.
- [ ] Add a global error-notification flow for every production automation.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

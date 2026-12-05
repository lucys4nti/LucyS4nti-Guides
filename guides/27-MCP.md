# MCP (Model Context Protocol) — Builder Field Guide

> Connect AI clients to local files, Postgres, and GitHub with one open standard  
> **Video Keyword:** `MCP` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/27-MCP.pdf)**

---

## Why This Matters
Previously, connecting N AI apps to M tools required N×M custom brittle integrations. MCP standardizes how AI hosts discover tools, resources, and prompts over JSON-RPC—acting like USB-C so any compatible tool server works across Claude, Cursor, VS Code, and custom agents.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **@modelcontextprotocol/server-filesystem** | Scoped local file R/W | `Free / MIT` | Grant AI access ONLY to explicit project directories |
| **@modelcontextprotocol/server-postgres** | Live schema & SQL queries | `Free / MIT` | Let agents inspect real DB tables using read-only queries |
| **@modelcontextprotocol/server-github** | Issues, PRs & repo search | `Free / MIT` | Manage pull requests & code reviews directly from chat |

## Verified Links & Repositories
- **[Model Context Protocol Official](https://modelcontextprotocol.io)** — Architecture, SDKs (Python/TS) & client compatibility list
- **[Official MCP Reference Servers](https://github.com/modelcontextprotocol/servers)** — Official open-source reference & community MCP servers

## Step-by-Step Quickstart
1. **Start with 2–3 focused MCP servers:** Pick only the tools your workflow actually uses (e.g., filesystem + GitHub or Postgres).
2. **Enforce least privilege:** Give database MCP servers a dedicated `READ ONLY` role (`SELECT` only), and scope filesystem paths strictly to project folders.
3. **Keep secrets in environment variables:** Pass tokens via `env` blocks in your client config—never hardcode keys into prompts.
4. **Build your own custom MCP in 30 lines:** Use the official Python (`FastMCP`) or TypeScript MCP SDK to wrap any internal company API.

## Commands & Config Snippet
```bash
// Minimal safe mcp_config.json example (scoped filesystem only):
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./my-project"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_SCOPED_TOKEN" }
    }
  }
}
```

## Common Pitfalls to Avoid
- **Avoid — Prompt injection from untrusted web/issue data:** If an MCP server fetches external untrusted web pages or GitHub issues while another MCP has write/shell access, guard write actions with user approval!
- **Avoid — Loading 15+ MCP servers at once:** Every server injects dozens of tool schemas into context—burning tokens and confusing tool selection.
- **Avoid — Installing unverified random npm MCP packages:** Local stdio MCP servers execute with your OS user permissions; audit the repo before running `npx`.

## 30-Second Audit Checklist
- [ ] Give database MCP servers a strictly READ-ONLY user.
- [ ] Scope filesystem MCP servers strictly to project folders.
- [ ] Keep active MCP server count small (2–4) to protect context & accuracy.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

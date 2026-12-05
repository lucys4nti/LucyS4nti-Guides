# Top 3 Open-Source LLM Harnesses — Field Guide

> Why Agent = LLM + Harness (and how to pick, install, and benchmark the top 3 open-source runtimes)  
> **Video Keyword:** `HARNESS` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/00-HARNESS.pdf)**

---

## Why This Matters
A raw LLM is stateless: it predicts tokens once and stops. What turns a model into an autonomous coding or ops engineer is the harness around it—the execution loop, context compaction, AST/hash-anchored file editing, terminal sandbox, and memory persistence. Benchmarking shows the exact same model scores wildly differently depending on the harness.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Oh My Pi (can1357/oh-my-pi)** | Peak coding accuracy & speed | `Open Source` | Hashline edits, Tree-sitter AST, Rust bash, self-extending tools |
| **OpenCode (anomalyco/opencode)** | Multi-provider daily coding CLI | `Open Source` | Swap Claude, GPT, Gemini, or local Ollama with zero lock-in |
| **Hermes Agent (NousResearch)** | Long-running autonomous ops | `Open Source` | Agent-curated persistent memory & skill reuse across sessions |

## Verified Links & Repositories
- **[Oh My Pi (#1 Minimalist)](https://github.com/can1357/oh-my-pi)** — Terminal-first harness with hash-anchored line edits, AST rewriting, and LSP diagnostics
- **[OpenCode (#2 Multi-Model)](https://github.com/anomalyco/opencode)** — Open-source terminal coding agent supporting cloud APIs and local LLMs
- **[Hermes Agent (#3 Memory)](https://github.com/NousResearch/hermes-agent)** — Self-evolving autonomous agent built for persistent VPS/server tasks

## Step-by-Step Quickstart
1. **Audit your bottleneck:** Need pure code-edit reliability? Start with Oh My Pi. Need model flexibility across teams? Pick OpenCode. Need 24/7 background tasks? Pick Hermes.
2. **Scope workspace permissions:** Run coding harnesses inside a git-tracked folder (never your home root) so `git diff` and `git checkout` act as instant undo.
3. **Connect MCP & local verification:** Wire a test runner (`pytest`, `tsc`, `npm test`) into the harness loop so the agent verifies its own edits before stopping.
4. **Track token & retry cost:** Enable context compaction or local small-model routing for file search while keeping frontier models for final patches.

## Commands & Config Snippet
```bash
# 1. Always isolate agent edits on a dedicated git branch first
git checkout -b feat/agent-experiment

# 2. Clone & inspect the 3 official repositories (check each README for latest install)
git clone https://github.com/can1357/oh-my-pi.git
git clone https://github.com/anomalyco/opencode.git
git clone https://github.com/NousResearch/hermes-agent.git

# 3. Verify changes cleanly after any agent run
git status && git diff --stat
```

## Common Pitfalls to Avoid
- **Avoid — Running without git commits:** Always start a clean branch (`git checkout -b agent-task`) before letting any harness edit multiple files.
- **Avoid — Bloating system prompts & MCPs:** Loading 20+ unused MCP tools wastes thousands of context tokens every turn—keep only the 2-3 tools needed for the task.
- **Avoid — Skipping sandbox boundaries:** Never pass production database write credentials or live SSH keys into an autonomous loop.

## 30-Second Audit Checklist
- [ ] Pick Oh My Pi if you want maximum benchmark efficiency & AST-level code edits.
- [ ] Pick OpenCode if you want one CLI that swaps cleanly between Claude, GPT, and Ollama.
- [ ] Pick Hermes Agent if you run long multi-step workflows that reuse learned skills.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

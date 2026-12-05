# Terminal AI Coding Agents — Comparison Guide

> Claude Code vs OpenCode vs Aider — workflows, pricing control, and repo safety  
> **Video Keyword:** `CODECLI` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/24-CODECLI.pdf)**

---

## Why This Matters
Terminal coding agents work inside your existing editor, tmux session, and CI scripts without forcing an IDE migration. Because they run tests, linters, and git commands directly in the shell, they catch and fix their own build errors before you even review the diff.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Claude Code** | Deep multi-file & MCP workflows | `Anthropic API/Pro` | Native subagents, hooks, skills & deep repo navigation |
| **OpenCode** | Vendor-neutral terminal agent | `Free / Open Source` | Run Claude, GPT, Gemini, or local Ollama in one interface |
| **Aider** | Git-first pair programming | `Free / Apache 2` | Repo map + clean automatic git commits per edit |

## Verified Links & Repositories
- **[Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code/overview)** — Anthropic's official agentic coding CLI with MCP & hooks
- **[OpenCode](https://github.com/anomalyco/opencode)** — Open-source terminal coding agent supporting any provider
- **[Aider](https://github.com/Aider-AI/aider)** — Open-source AI pair programmer with built-in repo map & git commits

## Step-by-Step Quickstart
1. **Always start on a clean git working tree:** Commit or stash work first so `git diff` cleanly isolates every line the AI touches.
2. **Feed verification commands early:** Tell the agent: 'Run `npm run typecheck` and `pytest` after editing and fix any failures.'
3. **Keep context focused:** Point agents to the exact module or failing test output instead of making them grep blind.
4. **Pair local Ollama models with Aider for zero cost:** Use `aider --model ollama_chat/qwen2.5-coder:14b` for routine refactoring offline.

## Commands & Config Snippet
```bash
# 1. Install Aider & run with local Ollama model
pip install aider-install && aider-install
aider --model ollama_chat/qwen2.5-coder:14b

# 2. Check OpenCode / Claude Code repos & docs
# https://github.com/anomalyco/opencode
# https://docs.anthropic.com/en/docs/claude-code/overview
```

## Common Pitfalls to Avoid
- **Avoid — Accepting massive unreviewed diffs:** Ask for small single-purpose commits or inspect `git diff` chunk-by-chunk before merging.
- **Avoid — Forgetting `.gitignore` / secrets boundaries:** Keep `.env` out of context and configure deny rules so agents don't print secrets.
- **Avoid — Not running tests after agent edits:** Even confident agents break edge cases—always verify tests/typecheck after the final edit.

## 30-Second Audit Checklist
- [ ] Start on a clean git branch before running autonomous edits.
- [ ] Include test/lint verification commands in your prompt.
- [ ] Choose OpenCode/Aider for local or multi-provider flexibility; Claude Code for deep MCP/subagent loops.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

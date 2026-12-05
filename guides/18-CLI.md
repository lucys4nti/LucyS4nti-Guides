# Modern Rust CLI Stack (5x Terminal Speed)

> Upgrade cd, grep, and history search with zoxide, ripgrep, and fzf  
> **Video Keyword:** `CLI` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/18-CLI.pdf)**

---

## Why This Matters
Most developers lose minutes every hour re-typing long `cd ../../../../` paths, searching `grep` through `node_modules`, and tapping the Up arrow 40 times to find a command from Tuesday. These three compiled binaries eliminate that friction completely.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **zoxide (`z`)** | Replaces slow `cd` | `Free / MIT (Rust)` | Learns frecency—type `z proj` from anywhere to jump instantly |
| **ripgrep (`rg`)** | Replaces slow `grep -rn` | `Free / MIT (Rust)` | Multi-threaded, auto-skips `.gitignore` & binaries |
| **fzf** | Universal fuzzy finder | `Free / MIT (Go)` | Interactive filter for `Ctrl+R` history, files & git commits |

## Verified Links & Repositories
- **[fzf](https://github.com/junegunn/fzf)** — Interactive command-line fuzzy finder
- **[ripgrep (rg)](https://github.com/BurntSushi/ripgrep)** — Blazing-fast recursive text search powering VS Code
- **[zoxide](https://github.com/ajeetdsouza/zoxide)** — Smarter cd command tracking your most frequent paths

## Step-by-Step Quickstart
1. **Install all three in one command:** Use `brew` (macOS), `winget` (Windows), or `apt`/`cargo` (Linux).
2. **Enable `fzf` keybindings:** Source fzf shell integration so `Ctrl+R` opens an instant fuzzy search over your entire command history.
3. **Initialize `zoxide` in your shell profile:** Add `zoxide init` to `~/.bashrc`, `~/.zshrc`, or PowerShell `$PROFILE`.
4. **Alias or muscle-memory `rg`:** Use `rg "TODO"` inside repos—never wait for `grep` to choke on `.git/` or `node_modules/` again.

## Commands & Config Snippet
```bash
# Install on macOS / Windows:
brew install fzf ripgrep zoxide
winget install junegunn.fzf BurntSushi.ripgrep.MSVC ajeetdsouza.zoxide

# Add to ~/.zshrc (or ~/.bashrc):
eval "$(fzf --zsh)"
eval "$(zoxide init zsh)"

# PowerShell ($PROFILE):
Invoke-Expression (& { (zoxide init powershell | Out-String) })
```

## Common Pitfalls to Avoid
- **Avoid — Forgetting to reload your shell profile:** Run `source ~/.zshrc` (or reopen terminal) after adding `zoxide init`.
- **Avoid — Searching hidden files when needed:** By default `rg` skips `.env`/dotfiles—pass `rg --hidden "KEY"` when intentionally auditing hidden files.
- **Avoid — Replacing `cd` before verifying scripts:** Keep `z` as `z` (instead of aliasing `cd=z`) if you run legacy scripts expecting strict `cd` behavior.

## 30-Second Audit Checklist
- [ ] Bind `Ctrl+R` to fzf so you never lose a past terminal command.
- [ ] Use `rg "pattern"` instead of `grep -rn` inside large repos.
- [ ] Initialize `zoxide` to jump across deep project trees with `z`.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

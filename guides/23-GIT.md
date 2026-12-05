# Visual Git Internals — Plumbing Field Guide

> How Blobs, Trees, Commits, and 41-byte branch pointers actually work inside .git  
> **Video Keyword:** `GIT` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/23-GIT.pdf)**

---

## Why This Matters
Developers fear `git rebase`, `reset`, and detached HEAD states because they treat Git like magic. Once you realize Git is just an immutable key-value store of snapshots with tiny text pointer files moving around, every command becomes predictable and recoverable via `git reflog`.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Blob object** | Compressed raw file bytes | `Content-addressed` | Deduplicates identical files across commits automatically |
| **Tree object** | Directory map (names + modes) | `Points to blobs/trees` | Connects filenames to blob hashes (blobs don't store names!) |
| **Commit object** | Root tree + parent + message | `Immutable snapshot` | Forms the directed acyclic graph (DAG) of repo history |

## Verified Links & Repositories
- **[Pro Git — Git Internals (Free Book)](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)** — Official deep dive into .git/objects, blobs, trees, and refs

## Step-by-Step Quickstart
1. **Inspect your latest commit directly:** Run `git cat-file -p HEAD` inside any repo to print the raw tree hash, parent commit hash, author, and message.
2. **Inspect the root Tree object:** Run `git ls-tree HEAD` to see every top-level file/folder mapped to its blob or subtree SHA.
3. **Look inside `.git/refs/heads/`:** A Git branch is literally a 41-byte file containing one commit hash! Creating a branch costs almost zero bytes.
4. **Use `git reflog` as your safety net:** Because old commits stay in `.git/objects` until garbage collection, `git reflog` lets you rescue 'lost' commits after a bad reset.

## Commands & Config Snippet
```bash
# Inspect raw Git plumbing objects in any repo:
git cat-file -p HEAD          # Print commit object
git ls-tree HEAD              # Print root tree -> blobs & subtrees
git rev-parse HEAD            # Show exact 40-char hash HEAD points to
git reflog -n 10              # Safety net: see recent HEAD movements
```

## Common Pitfalls to Avoid
- **Avoid — Committing huge binaries (MP4s / ZIPs / weights):** Because every commit keeps referenced snapshots in `.git/objects`, committing a 500MB binary bloats every clone forever—use `.gitignore` or Git LFS.
- **Avoid — Panicking after `git reset --hard`:** As long as you had committed the work once, `git reflog` shows the previous SHA so `git reset --hard <SHA>` restores it in 1 second.
- **Avoid — Confusing staging (`index`) with working tree:** `git add` hashes files into blobs and updates `.git/index` immediately—even before `git commit`.

## 30-Second Audit Checklist
- [ ] Blob = file bytes; Tree = folder structure; Commit = snapshot + parent.
- [ ] Branches are tiny 41-byte text files pointing to one commit hash.
- [ ] Keep large binaries/renders out of Git history using `.gitignore`.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

# Local LLM Runners — Hardware & Setup Field Guide

> Run private coding and chat LLMs offline with Ollama, llama.cpp, and LM Studio  
> **Video Keyword:** `LOCALAI` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/16-LOCALAI.pdf)**

---

## Why This Matters
Modern 7B to 32B open-weight models quantized to 4-bit (`Q4_K_M`) fit comfortably on consumer laptops and GPUs. Running locally removes per-token API bills, eliminates cloud rate limits, and guarantees private codebases or documents never leave your machine.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **Ollama** | CLI + local REST API server | `Free / MIT` | One-command `ollama run`; OpenAI-compatible `/v1` API |
| **llama.cpp** | Maximum raw tokens/sec | `Free / MIT` | C/C++ engine powering Apple Silicon Metal, CUDA & Vulkan |
| **LM Studio** | Polished desktop GUI | `Free desktop` | Visual VRAM fit calculator, chat UI & local server toggle |

## Verified Links & Repositories
- **[Ollama](https://github.com/ollama/ollama)** — Docker-style CLI to pull, quantize, and serve local LLMs
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — Ultra-fast C/C++ GGUF inference engine
- **[LM Studio](https://lmstudio.ai)** — Desktop app to discover, test, and serve local GGUF models

## Step-by-Step Quickstart
1. **Match model size to your VRAM/Unified Memory:** 8GB RAM/VRAM -> 7B/8B Q4 models; 16GB -> 14B Q4; 24GB–32GB -> 32B Q4 for serious coding.
2. **Install Ollama or LM Studio:** Start with Ollama if you want CLI/API scripts (`http://localhost:11434`), or LM Studio for visual chat.
3. **Store models on your fastest NVMe drive:** Loading a 10GB model from an old SATA/HDD takes forever; NVMe loads in ~2 seconds.
4. **Connect to your editor or agent harness:** Point OpenCode, Aider, or Continue.dev at `http://localhost:11434/v1` for zero-cost offline coding.

## Commands & Config Snippet
```bash
# 1. Pull & run a fast local coding model with Ollama
ollama pull qwen2.5-coder:7b
ollama run qwen2.5-coder:7b

# 2. Test the local OpenAI-compatible API endpoint
curl http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5-coder:7b","messages":[{"role":"user","content":"Write a bash one-liner"}]}'
```

## Common Pitfalls to Avoid
- **Avoid — Spilling layers into slow system RAM:** If a model exceeds GPU VRAM, tokens/sec plummets 5-10x—drop one quantization tier (`Q4_K_M` instead of `Q8_0`) so 100% fits on GPU.
- **Avoid — Tiny default 2k/4k context windows:** Increase context length (`num_ctx` in Ollama) to 16k–32k when feeding codebases, watching VRAM usage.
- **Avoid — Exposing Ollama port 11434 to public LAN/WAN:** Keep `OLLAMA_HOST=127.0.0.1` unless secured behind auth/VPN.

## 30-Second Audit Checklist
- [ ] 8GB RAM/VRAM -> 3B–8B Q4_K_M; 16GB–24GB -> 14B–32B Q4_K_M.
- [ ] Keep 100% of model layers inside GPU VRAM / Apple Unified Memory.
- [ ] Store GGUF weights on an NVMe SSD for fast cold starts.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

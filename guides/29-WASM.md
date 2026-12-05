# WebAssembly (Wasm) — Architecture & Demo Guide

> How C++, Rust, FFmpeg, and DuckDB execute near-natively inside sandboxed browser tabs  
> **Video Keyword:** `WASM` · **[Download 2-Page PDF Field Guide](https://github.com/Dawiddym-cyber/LucyS4nti-Guides/raw/main/pdfs/29-WASM.pdf)**

---

## Why This Matters
JavaScript wasn't built for 3D CAD rendering, video transcoding, or gigabyte-scale SQL queries. WebAssembly gives browsers a compact binary instruction format compiled from Rust, C++, or Go—running at near-native speed inside a memory-safe sandbox with zero server upload costs.

## Comparison at a Glance
| Option | Best For | License / Tier | Key Advantage |
| :--- | :--- | :--- | :--- |
| **FFmpeg.wasm** | In-browser video/audio editing | `Free / MIT` | Trim, convert & filter media without uploading to a server |
| **DuckDB-Wasm** | Local analytical SQL in browser | `Free / MIT` | Query multi-megabyte Parquet/CSV files right inside a web tab |
| **WASI / Cloud Edge Wasm** | Serverless micro-sandboxes | `Open Standard` | Sub-millisecond cold starts vs heavy Linux containers |

## Verified Links & Repositories
- **[FFmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm)** — FFmpeg compiled to WebAssembly for client-side browser media apps
- **[DuckDB-Wasm](https://github.com/duckdb/duckdb-wasm)** — Analytical SQL database running natively in browser tabs
- **[WebAssembly.org](https://webassembly.org)** — Official WebAssembly & WASI specifications

## Step-by-Step Quickstart
1. **Know when Wasm beats backend APIs:** Great for CPU-heavy local privacy tools: image/video tools, PDF parsers, audio DSP, local vector search, and CAD.
2. **Keep JS <-> Wasm boundary chatter minimal:** Passing tiny strings back and forth 10,000 times adds overhead; pass bulk typed arrays (`Uint8Array`) instead.
3. **Run heavy Wasm modules inside Web Workers:** Offload Wasm execution to a Web Worker so the browser UI stays locked at 60 FPS.
4. **Enable Cross-Origin Isolation headers for SharedArrayBuffer:** Multi-threaded Wasm (pthreads) requires `COOP` and `COEP` HTTP headers on your static host.

## Commands & Config Snippet
```bash
# Build a Rust -> WebAssembly package with wasm-pack:
cargo install wasm-pack
wasm-pack new hello-wasm
cd hello-wasm
wasm-pack build --target web

# Compress & optimize output .wasm binary:
wasm-opt -Oz pkg/hello_wasm_bg.wasm -o pkg/hello_wasm_bg.wasm
```

## Common Pitfalls to Avoid
- **Avoid — Shipping unstripped 30MB `.wasm` binaries:** Always compile `--release`, strip debug symbols, run `wasm-opt -Oz`, and serve with Brotli/Gzip compression.
- **Avoid — Blocking the main UI thread:** Running synchronous Wasm transcoding on the main thread freezes scrolling and clicks—always wrap in a Web Worker.
- **Avoid — Assuming Wasm hides proprietary secrets:** Users can still inspect `.wasm` modules shipped to their browser—never embed private API keys inside Wasm.

## 30-Second Audit Checklist
- [ ] Run heavy Wasm modules in a Web Worker so UI stays responsive.
- [ ] Optimize binary size with `wasm-opt -Oz` + Brotli compression.
- [ ] Set `COOP`/`COEP` headers if using multi-threaded `SharedArrayBuffer`.

---
*Free educational resource from **[@LucyS4nti](https://www.youtube.com/@LucyS4nti)** — always verify commands before running in production.*

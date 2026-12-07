# Steady_Alex bookmarks, 2026-12-07

Account @Steady_Alex (default X connector, id 2093905271701590017). Folders: Keep an eye on this, For Workbench, Moodils, Cool tech to try, tech updates, TL;DR?, Memes, Cyber. Times are America/Chicago (CST, UTC-6).

## Morning run (~7:50am CT)

1 new bookmark, 0 memes.

### Keep an eye on this

**RDMA-anywhere v0.2.0 (@nb4ld, Nicolas)**
- Post: https://x.com/nb4ld/status/2129910588331766159 (Dec 7 2026, 6:07am CT)
- What: unified RDMA stack across Linux (x86-64) and macOS (arm64, Apple silicon): standard libibverbs, librdmacm and libfabric APIs over a shared transport engine (rdmany) and pluggable PHY drivers. Links machines over Thunderbolt 4/5 or USB4 host-to-host cables (rated data cable required). Works with MPI (Open MPI, MPICH), MLX and exo via JACCL, llama.cpp RPC, rdma-core tools. Post: under 3 us latency, Linux and Mac M1 to M6 mixed. README v0.2.0 is experimental (both ends must run the same release; wire format may change). README figures (0.2.0, 2026-12-07): two Mac mini M1 2.6-3.7 us one-way (8 B), 4.73 GB/s one cable, 7.43 GB/s MPI / 7.77 GB/s verbs over two cables; MacBook Pro M5 Max to AMD USB4 Linux 3.2-5.1 us, about 2.5-2.7 GB/s; AMD USB4 to Intel TB4 Linux 3.6-4.5 us, 1.3-3.1 GB/s. Linux needs a self-built kernel module (tested Debian 13 kernel 6.12, Ubuntu 26.04 kernel 7.0) and matching rdma-core build; macOS needs a self-built kext (README: SIP disabled, dedicated Apple silicon Macs; tested macOS 26.3 and 26.4; Intel Macs unsupported).
- Repo: https://github.com/nbald/rdma-anywhere (0 stars at fetch; no LICENSE file at repo root found; no releases listed). Docs: docs/install-linux.md, docs/install-macos.md, benchmarks/README.md in repo.

## Noon run (~11:50am CT)

2 new bookmarks, 0 memes.

### Cool tech to try

**Zword (@weezerOSINT, sai2fast/zword)**
- Post: https://x.com/weezerOSINT/status/2129835255398027272 (Dec 7 2026, 1:07am CT)
- What: open-source reverse-engineering / decompilation engine for AI agents, written in Rust; ships `zword` (CLI) and `zword-mcp` (MCP server). Decompiles functions to typed C pseudocode; reads executables, libraries, firmware, IPSW, kernelcaches, dyld shared caches, APK, IPA, disk images, console packages. README claims: 39x faster than Ghidra 12.2 and 41x less RAM across eight binaries; 34,063 functions in 18 seconds across five binaries; pseudocode wins 53 to 33 (18 ties) against Ghidra 12.2 in a function-by-function comparison.
- Repo: https://github.com/sai2fast/zword (0 stars at fetch). License: Apache 2.0 (README badge). Platforms: Linux, macOS, Windows; no JVM or Python runtime needed.

### Moodils

**Project Maya v1.2.5 (@PeasantSmith, mw00/project-maya)**
- Post: https://x.com/PeasantSmith/status/2129889516580188217 (Dec 7 2026, 4:43am CT)
- What: release of Project Maya, a local runner for large open-weight models on own GPUs (CPU, NVIDIA CUDA, AMD HIP, Intel Arc SYCL, Windows; OpenAI- and Anthropic-compatible API; chat, pictures). v1.2.5 adds optional per-request refusal ablation for Qwen4-35B-A3B (`--ablation on` in setup, Models page, per chat, or `"ablate": true` per API request; off by default; downloads an 8.6 KB direction file `Qwen4-35B-A3B-refusal-direction.gguf`). Post figures on a 104-prompt test set: refusals 100% to 1% on UD-Q4_K_XL and 99% to 1-2% on UD-IQ1_S, zero loops. Also fixes for Inkling 2 Mini, DeepSeek-V4.1-Flash, Hy4-Flash, MiniMax-M3.1-Flash, vision CPU fallback, Windows Visual Studio CMake fallback, crash diagnostics. Release published 2026-12-07 03:39 CT by mw00.
- Release: https://github.com/mw00/project-maya/releases/tag/v1.2.5 ; repo: https://github.com/mw00/project-maya (MIT License).
- Hugging Face: https://huggingface.co/peasantsmith/Qwen4-35B-A3B-Maya-GGUF (GGUF, base model Qwen/Qwen4-35B-A3B, license apache-2.0, last modified 2026-12-07). Other Maya GGUF repos by peasantsmith are listed in the repo README (GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, MiniMax-M3.1-Flash, Hy4-Flash, Inkling 2 Mini, Inkling 2 Small, Ling-3.2-air).

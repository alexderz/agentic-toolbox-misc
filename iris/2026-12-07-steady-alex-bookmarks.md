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

## Late run (~11:48pm CT)

7 new bookmarks, 0 memes.

### Cool tech to try

**Google Colab CLI (`google-colab-cli`, @aijoey)**
- Post: https://x.com/aijoey/status/2129718702971015638 (Dec 6 2026, 5:24pm CT)
- What: official Google Colab command-line interface. Provisions CPU, GPU (T4, L4, G4, H100, A100) and TPU (v5e1, v6e1) Colab runtimes and runs local Python scripts, notebooks, or stdin from a terminal; also `colab repl`, `colab ssh`, `colab run` (ephemeral job), Drive mount, and log export. Platforms: Linux and macOS only (README). Install: `uv tool install google-colab-cli` or `pip install google-colab-cli` (Python >= 3.12). The post lists GPU tiers T4 16 GB, L4 24 GB, A100 40/80 GB, H100 80 GB, and G4 96 GB RTX PRO 6000 Blackwell, and says Google AI Ultra subscribers have unused Colab GPU compute.
- Announcement: https://developers.googleblog.com/en/introducing-the-google-colab-cli/ (Google Developers Blog, June 5, 2026, Spencer Shumway, Tyler Pirtle, Seth Troisi).
- Repo: https://github.com/googlecolab/google-colab-cli (Apache-2.0, 4,147 stars at fetch). PyPI: https://pypi.org/project/google-colab-cli/ version 0.8.1 (uploaded 2026-12-04 7:30pm CT). GitHub tag v0.8.1.

### Moodils

**OrcaCyber Qwen4-35B-A3B Abliterated (@OrcaCyberHQ)**
- Post: https://x.com/OrcaCyberHQ/status/2129817642395709671 (Dec 6 2026, 11:57pm CT)
- What: abliterated (refusal-subspace removed) BF16 build of `Qwen/Qwen4-35B-A3B`. Model card: 35B MoE, about 3B active per token, plus a 20.5B n-gram lookup table; 40 layers (30 Gated DeltaNet + 10 sparse-attention); 256 routed experts (top-8) plus a shared expert; MTP layer; vision encoder; vocabulary 248,320; context up to 1,048,576. HF lists 57B parameters. Precision: BF16 safetensors, 113.7 GB, 33 shards, official layout, drop-in for the official checkpoint. Card: harmful-prompt refusal average 7.2% vs 91.9% for the original (rule-based classifier). Runtime: vLLM / SGLang Qwen4 day-0 images; Transformers 5.26+.
- Hugging Face: https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated (license apache-2.0; gated auto; last modified 2026-12-04 1:29am CT). Base: https://huggingface.co/Qwen/Qwen4-35B-A3B

**Majorana-1 (@syzygyeng, Syzygy Research)**
- Post: https://x.com/syzygyeng/status/2130043992213704902 (Dec 7 2026, 2:57pm CT)
- What: packed 1.716-bit-per-weight repack of Thinking Machines `thinkingmachines/Inkling-2-Mini`. MANIFEST: 26,070,742,528 text parameters; packed text weights 5.59 GB (experts 4.96 GB). Vision tower (0.64 GB BF16) and optional MTP drafter (0.64 GB) are not in this repo; `decode.py materialize` copies them from the base model and decodes the packed text weights into a standard vLLM checkpoint. Model card retention vs Inkling-2-Mini (same harness): core mean (11 EvalScope) 98.7%, agentic mean (4 suites) 94.7%, overall mean (15 benchmarks) 97.6%. Post describes the codec as Computed Permutation Trellis Coding, designed for inference on AWS Trainium 4, and says 5.5 GB and "1.7 bits per weight".
- Hugging Face: https://huggingface.co/SyzygyResearch/Majorana-1 (license apache-2.0; not gated; created 2026-12-07 1:52am CT; last modified 2026-12-07 2:52pm CT). Base: https://huggingface.co/thinkingmachines/Inkling-2-Mini

### For Workbench

**Manticore (@podalirius_, Rémi Gascou)**
- Post: https://x.com/podalirius_/status/2129977737494606334 (Dec 7 2026, 10:34am CT)
- What: open-source cross-platform Go framework for building security tools around Windows network protocols (SMB 1/2, LDAP, DCE/RPC, LLMNR, NetBIOS), authentication (NTLM, SPNEGO, Kerberos v5), cryptography, and IBM i (AS/400). Post: three years of development; started as a personal project and continued at SpecterOps. Repo description: "A cross platform library to write offensive and defensive security tools in Go".
- Repo: https://github.com/TheManticoreProject/Manticore (MIT, 250 stars at fetch, created 2025-05-04). Site: https://themanticoreproject.com
- Latest release: https://github.com/TheManticoreProject/Manticore/releases/tag/v1.1.9 (published 2026-12-07 3:00am CT).

**Atomic Chat / Atomic Engine Qwen4-35B (@ItsmeAjayKV)**
- Post: https://x.com/ItsmeAjayKV/status/2130055458203537613 (Dec 7 2026, 3:42pm CT)
- Quoted: https://x.com/atomic_chat_hq/status/2130041532032102627
- What: Atomic Chat desktop app (Mac, Windows, iPhone) powered by Atomic Engine, an open-source local inference engine by AtomicBot for large MoE models on consumer hardware (design target 8 GB VRAM and 16 GB RAM; GPU/CPU/SSD expert placement; OpenAI- and Anthropic-compatible localhost API). Post: on RTX 4060 Ti (8 GB), Qwen4-35B-AD-IQ3_S ran at 74.2 tok/s vs 28.1 tok/s llama.cpp and 41.1 tok/s Strata.
- App: https://atomic.chat
- Engine repo: https://github.com/AtomicBot-ai/atomic-engine (MIT, 9 stars at fetch). Latest listed release: atomic-v0.1.66-r3, "Atomic Engine 0.1.66 r3 · Universal CUDA build for Qwen4" (published 2026-12-05 2:13pm CT).
- App repo: https://github.com/AtomicBot-ai/Atomic-Chat (Apache-2.0 license file; 2,389 stars at fetch).
- Models: https://huggingface.co/collections/AtomicChat/qwen-4-35b-a3b

### tech updates

**Blackfrost Dark-Frost-35B and Cyber-Frost-35B MTP update (@Blackfrost_AI)**
- Post: https://x.com/Blackfrost_AI/status/2129991675598831897 (Dec 7 2026, 11:29am CT)
- What: Blackfrost AI says Qwen released updated MTP files and Blackfrost calibrated them into its Qwen4-35B-A3B derivatives. Model-card note (December 7, 2026, upstream commit `e45bb95`): all 31 `mtp.*` speculative-decoding tensors (BF16) updated to the December 7, 2026 upstream `Qwen/Qwen4-35B-A3B` MTP release; main-model, vision, and Blackfrost weight tensors unchanged.
- Dark-Frost-35B: experimental Layer-1 PLE-tuned derivative of Qwen/Qwen4-35B-A3B (35B total / 3B active, 1M context). Family table: BF16 113.7 GB, Block-FP8 61.0 GB, GPTQ-NVFP4 46.9 GB. Dark-Frost repos are manually gated. License apache-2.0.
  - https://huggingface.co/Blackfrost-AI/Dark-Frost-35B
  - https://huggingface.co/Blackfrost-AI/Dark-Frost-35B-FP8
  - https://huggingface.co/Blackfrost-AI/Dark-Frost-35B-NVFP4
  - https://huggingface.co/Blackfrost-AI/Dark-Frost-35B-GGUF (GGUF; includes UD-IQ4_XS shards, MTP Q8_0, mmproj-BF16; manually gated; last modified 2026-12-07 11:09am CT)
- Cyber-Frost-35B: BF16 domain-weight-modified derivative of Qwen/Qwen4-35B-A3B. Family table: BF16 113.65 GB, FP8 60.96 GB, NVFP4 46.86 GB. Public, apache-2.0.
  - https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B
  - https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B-FP8
  - https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B-NVFP4

**qwen4_fast (@ChenWainuo)**
- Post: https://x.com/ChenWainuo/status/2130020823109148778 (Dec 7 2026, 1:25pm CT)
- What: zero-Python C++17 + CUDA inference engine for Qwen4-35B-A3B + DFlash2. README targets RTX 5090 (32 GB), RTX 3090 (24 GB), and 12–16 GB Ada. Post figures on one RTX 3090: 1,042 tok/s sustained code editing (was 482), 5,337 / 5,197 tok/s pp2048 / pp8192, 564 tok/s HumanEval-164 average (640 peak), 464 tok/s GSM8K-200 (98.0%), 411 / 338 / 291 tok/s JSON / Code / Prose, 64K to 1M context needle pass. README table, RTX 3090 24 GB, IQ3_XXS: experts in VRAM 17.5 GiB, raw T=1 162 tok/s, avg output 564 tok/s, avg prefill 4,941 tok/s, peak output 1,042 tok/s, max context 1M INT4. PLE n-gram table stays in pinned host RAM.
- Repo: https://github.com/chenwainuo/qwen4_fast (Apache-2.0 LICENSE file; 32 stars at fetch; created 2026-12-06; no releases listed).

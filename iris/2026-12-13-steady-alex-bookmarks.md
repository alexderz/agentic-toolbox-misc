# Steady_Alex bookmarks, 2026-12-13

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## Noon run (~12:00pm CT, 2026-12-13)

9 new bookmarks, 0 memes. Moodils 2, For Workbench 2, Cool tech to try 2, tech updates 2, Keep an eye on this 1. The X connector's get_posts_by_id returned a billing-scope error on this run; post text came from the bookmark JSON and web copies of the posts.

### Moodils

**Swift Qwen4-35B-A3B (UkisAI)**
- Post: https://x.com/jovan_kis/status/2131473449088393430 (id 2131473449088393430)
- What: reasoning-efficient post-trained derivative of Qwen4-35B-A3B (contextual on-policy distillation plus adaptive entropy-sparing; module-decoupled on-policy distillation for the hybrid-attention MoE). Card figures, base vs Swift, at xhigh reasoning effort: Terminal-Bench 2.1 70.11% to ~77.12% (median thinking tokens -54.2%, mean -48.2%); DeepSWE v1.1 52.21% to 53.39%; LiveCodeBench 65.03% to 72.16%; AIME 2026 94.00% to 95.33%; GPQA-Diamond 87.07% to 87.17%; MMLU-Pro 84.91% to 84.48%. The "2.5x faster" figure from the post is not stated in the model card text.
- Links: Hugging Face https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B ; GGUF https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GGUF ; GSQ-RCO GGUF https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF ; FP8 https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-FP8 ; MLX 4-bit https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-MLX-4bit ; product page https://ukisai.com/products/swift ; eval logs https://github.com/UkisAI/Swift-Qwen4-35B-A3B-evals ; benchmark configs https://github.com/UkisAI/Benchmark_configs ; base model https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: Apache 2.0 (HF card; repo is marked gated on the card header, API shows not gated). Base model Apache 2.0.
- Size/hardware: BF16 safetensors 33 shards, 105.1 GiB; GGUF Q8_0 55.9 GiB, Q4_K_M 33.6 GiB (GPQA-D 85.96% and 83.94%). Card serves BF16 with vLLM, context 262,144.
- Release: UkisAI; HF repo created Dec 7 2026, last modified Dec 11 2026; base Qwen4-35B-A3B repo created Dec 3 2026.

**Qwen4-35B-A3B GSQ-RCO GGUF quantization (ISTA-DASLab, Institute of Science and Technology Austria)**
- Post: https://x.com/BaiZhongzh20198/status/2131231837435703613 (id 2131231837435703613; Chinese-language)
- What: non-uniform mixed-precision GGUF quants of Qwen/Qwen4-35B-A3B made with GSQ (Gumbel-Softmax Quantization) and RCO (Riemannian Constrained Optimization). Builds: IQ2_S 2.75 bpw (11.88 GB on GPU), Q2_K_XL 3.00 (12.96 GB), IQ3_XXS 3.25 (14.03 GB), IQ3_S 3.50 (15.11 GB); base BF16 on GPU 69.06 GB. Card: IQ3_XXS and IQ3_S reach 100.2% and 98.4% of the base model's 5-benchmark task average (75.91: AIME25, GPQA-Diamond, LiveCodeBench v6, Terminal-Bench 2.1, DeepSWE 1.1). Token embedding (1.02 GB) stays in system RAM; n-gram table (BF16 40.96 GB or Q8_0 21.76 GB) is read from SSD. Vision projector mmproj 0.90 GB. Post's "4GB GPU minimum, 16GB recommended" and "DeepSeek Harness" agent claims are not in the model card.
- Links: Hugging Face https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF ; GSQ code https://github.com/IST-DASLab/GSQ (Apache-2.0) ; RCO code https://github.com/IST-DASLab/RCO (Apache-2.0) ; papers https://arxiv.org/abs/2604.18556 (GSQ), https://arxiv.org/abs/2605.00649 (RCO) ; lab https://github.com/IST-DASLab
- License: Apache 2.0.
- Release: ISTA-DASLab; HF repo created Dec 5 2026, card updated Dec 8 2026; ~4.1M downloads, 2,023 likes at check time.

### For Workbench

**HyperFrames (HeyGen)**
- Post: https://x.com/slash1sol/status/2131819796492939503 (id 2131819796492939503; posted Dec 12 2026 18:33 UTC / 12:33pm CT)
- What: open-source framework and AI video editor: HTML, CSS, JavaScript and media rendered to deterministic MP4 (headless Chrome seek plus FFmpeg); CLI, agent skills for Claude Code, Codex, Cursor; free Studio desktop and browser app. Post's claim that OpenAI made the GPT-6.3 Astra launch video with it matches OpenAI's @dkundel write-up (Dec 11 2026): Codex thread with Python UI animation, Blender 3D, and HyperFrames components ("motion library"); first cut 30M tokens, 40M with research.
- Links: repo https://github.com/heygen-com/hyperframes ; site https://hyperframes.studio ; docs https://hyperframes.heygen.com/introduction ; npm https://www.npmjs.com/package/hyperframes ; OpenAI post https://x.com/OpenAIDevs/status/2131537032006762719 ; dkundel article https://x.com/dkundel/article/2131522632688291959
- License: Apache 2.0. Requires Node >= 22.19 and FFmpeg. Studio Pro $25/month optional (per third-party page jusnod.com, Nov 10 2026).
- Release: HeyGen; repo created Mar 10 2026; latest release v0.10.41 (Dec 13 2026 12:33 UTC); ~101.7k GitHub stars at check time.

**text-to-cad, implicits skill (earthtojake)**
- Post: https://x.com/earthtojake/status/2131102148629061704 (id 2131102148629061704; Dec 10 2026 thread on implicit modelling)
- What: agent plugin and local CAD toolchain (`cad` Python CLI): parts and assemblies as build123d Python (STEP, STL, 3MF, GLB, DXF), plus skills for PCB (KiCad), FEA (CalculiX), engineering drawings, 3D printing, robot simulation, SendCutSend. The `implicits` skill (invoked as /implicit) writes shapes as signed-distance fields in a `.gsl` file, drawn live in the viewer with parameter sliders and meshed to STL/3MF/GLB (no STEP). Thread demo: sandworm in 350 lines of code; created with the omega-core plugin by @bcourter (Omega Core GA announced Dec 8 2026: https://www.blakecourter.com/2026/12/08/omega-core.html).
- Links: repo https://github.com/earthtojake/text-to-cad ; skill https://github.com/earthtojake/text-to-cad/blob/main/skills/implicits/SKILL.md ; site https://www.texttocad.dev ; docs https://www.texttocad.dev/docs ; PyPI https://pypi.org/project/cad/
- License: MIT. Install: `curl -fsSL https://texttocad.dev/install.sh | sh` (installs uv, `cad`, plugins). Works with 24 listed agents including Claude Code, Codex, Cursor, Gemini CLI, Grok Build, Antigravity.
- Release: earthtojake; repo created Apr 22 2026; latest v0.11.25 (Dec 10 2026); ~28.7k stars.

### Cool tech to try

**Gemini 4 Neon + Antigravity ADB phone tune-up prompt (post by @NullNekoAI)**
- Post: https://x.com/NullNekoAI/status/2131350794863788525 (id 2131350794863788525; Dec 11 2026)
- What: a two-phase copy-paste prompt run in an agent (Antigravity with Gemini 4 Neon, Claude Code, or Codex) over ADB (USB or Wireless Debugging), no root. Phase 1 read-only audit of 5 areas: memory/ZRAM, CPU/thermals, background battery whitelist, refresh rate/animation/ART compilation, storage/DNS. Phase 2 only approved changes, with a revert command before each edit, auto-rollback on connectivity loss, before/after benchmark. Excluded: core OS services, banking/payment apps, calls, SMS, thermal limits, logins. Outcome claims in the post (less overheating, longer battery, tens of GB freed) are the author's, with no measurements given. Earlier similar Japanese post: https://x.com/k_matsumaru/status/2129926348542247113 (Dec 7 2026; ZRAM 99.9% used on its device).
- Related tool: Android AI Optimizer MCP server for Antigravity (open source, Audit, Snapshot, Human Approval, Execute, Benchmark pipeline): https://glama.ai/mcp/servers/HamzaShaikhAI/android-ai-optimizer
- Gemini 4 Neon: Google model rolled out in Antigravity Nov 18 2026 to Google AI Pro/Ultra; https://antigravity.google/blog/gemini-4-neon-in-google-antigravity/ . Prompt itself: no license stated.

**OCRia-nano-1.5 (LlamaIndex)**
- Post: https://x.com/jerryjliu0/status/2131115393674784831 (id 2131115393674784831; quotes https://twitter.com/llama_index/status/2131068842017186024)
- What: CPU document-parsing pipeline for LiteParse (detector-recognizer OCR, four recognizers: Latin, CJK, right-to-left, ~17 other scripts; LayoutNet table/layout model). 32M parameters, 55 MB (nano-1.0: 8.2M, 31 MB). ParseBench-2 score 63.1, OmniParseBench 78.3; ParseBench-2 text 74.77, tables 67.74 (PaddleOCR-VL-1.8 text 77.31, tables 80.79; Granite-Docling-v2-500M text 71.23, tables 67.89). Speed 26.4 pages/s on 16 vCPU / 32 GiB (Modal), $5.71 per 1M pages at 4 vCPU (12.28 pages/s). ONNX Runtime, also WebAssembly. Not standalone: runs through LiteParse; LiteParse 2.23+ required.
- Links: Hugging Face https://huggingface.co/llamaindex/OCRia-nano ; blog https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 ; docs https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ ; LiteParse https://github.com/run-llama/liteparse ; ParseBench https://github.com/run-llama/ParseBench ; tech report https://arxiv.org/abs/2611.38018 ; larger sibling https://huggingface.co/llamaindex/OCRia-1
- License: OCRia-nano Model License (modified Open RAIL-M; free for research/evaluation/internal R&D; HF license field "other"). Install: `pip install -U liteparse`, `lit models pull ocria-nano`.
- Release: LlamaIndex, announced Dec 10 2026 (blog by Logan Markewich); OCRia-nano-1.0 released ~Nov 3 2026.

### tech updates

**LangExtract (Google)**
- Post: https://x.com/mdancho84/status/2131063664773877929 (id 2131063664773877929; thread with image)
- What: Python library that extracts structured information from unstructured text with LLMs, using user instructions and examples, with source grounding and interactive visualization; supports Gemini, OpenAI, and local models via Ollama. Post's "just released" wording: the repo was created Jul 8 2025; latest release v1.7.2 (Nov 7 2026), v1.7.1 Oct 8 2026, v1.7.0 Sep 13 2026.
- Links: repo https://github.com/google/langextract ; PyPI https://pypi.org/project/langextract/ ; live demo https://google-langextract.hf.space/
- License: Apache 2.0. Cost: free library; hosted-model API usage billed by the chosen provider. ~39.7k stars.
- Post's "$100K enterprise tools" comparison: not found in a primary source.

**Qwen4-35B-A3B PLE precision test (@unbug)**
- Post: https://x.com/unbug/status/2132095348621611519 (id 2132095348621611519; video only; related follow-up https://x.com/unbug/status/2132138035122962852 "UD Q8 + UD BF16 PLE", Dec 13 2026)
- What: post says switching Qwen4-35B-A3B's PLE (n-gram embedding table) from Q8 to BF16 improves output quality without losing speed, versus enabling the "Loop" option. Post has no numbers in text. Context: the PLE table is 20B parameters (card of ISTA GSQ-RCO GGUF: BF16 40.96 GB, Q8_0 21.76 GB, read from SSD in llama.cpp). Loop = "Looped Qwen4 35B-A3B", a 22.8 MB add-on looping the 16 middle layers three times (author claim LiveCodeBench v6 48.3% to 66.7%): https://pasqualepillitteri.it/en/news/39787/looped-qwen4-35b-a3b-recurrent-depth-adapter
- Links: base model https://huggingface.co/Qwen/Qwen4-35B-A3B (Apache 2.0, created Dec 3 2026) ; Unsloth guide https://unsloth.ai/docs/models/qwen4 ; example mixed-quant PLE GGUF https://huggingface.co/Jlfn/Qwen4-35B-A3B-Mixed-Quant-SSD-PLE-GGUF
- Specific GGUF files used by the author: not found.

### Keep an eye on this

**Helix Foundry (HelixDB)**
- Post: https://x.com/pauliusztin_/status/2131018601104592905 (id 2131018601104592905)
- What: open-source "ontology" app: connects databases, SaaS tools and documents, an ontology agent drafts entity/relationship/rule types for review, loads into HelixDB as one graph with row/quote provenance, Explorer UI, and an Analyst that answers questions with cited sources; MCP access for agents. Connectors include PostgreSQL, MySQL, SQL Server, Oracle, SAP HANA, MongoDB, Snowflake, BigQuery, Redshift, Databricks, ClickHouse, S3, Stripe, PostHog, GitHub, Linear, Slack, Notion, Google Workspace, Salesforce, HubSpot, Atlassian, Microsoft 365 and files (README). Local install is single-user, no sign-in or roles (HelixDB page).
- Links: repo https://github.com/HelixDB/helix-foundry ; hosted https://foundry.helix-db.com ; docs https://docs.helix-db.com/foundry ; enterprise https://www.helix-db.com/foundry/enterprise ; HelixDB docs https://docs.helix-db.com
- License: Apache 2.0 (site, backend, three images, and HelixDB). Run locally: Docker Compose v2, ports 3000 and 8333, a few GB of images; AI from ANTHROPIC_API_KEY or OPENAI_API_KEY, or Ollama / LM Studio. Hosted: free sample company; Helix Cloud managed HelixDB plans from $5/month (HelixDB page, Dec 3 2026).
- Release: HelixDB (Y Combinator-backed per its site); repo created Oct 7 2026; no tagged GitHub release; ~2.6k stars.

## 4pm run (~3:50pm CT, 2026-12-13)

2 new bookmarks, 0 memes. Moodils 1, Keep an eye on this 1. Both were the two newest bookmarks on the account. The Moodils item was also recorded outside iris/ in model-testing/iris-followups/2026-12-13-followup.md (direct intake, 2:00pm CT); it had not been filed in iris/.

### Moodils

**Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF (banyohavlusu23)**
- Post: https://x.com/HuggingModels/status/2131980690451517713 (id 2131980690451517713; @HuggingModels; posted Dec 12 2026 11:13pm CT)
- What: community 1-epoch BF16 LoRA fine-tune (r=32, alpha=32, lr 5e-5, cosine decay, effective batch 8, MoE routers frozen; targets attention, GatedDeltaNet and shared_expert, 220 tensors) of Qwen/Qwen4-35B-A3B on 400 curated coding and debugging trajectories from Fable 5 (max_seq 4096, response-only loss), merged FP32-accumulated into BF16 and exported to GGUF; loss 0.6559 to 0.4947 over 50 optimizer steps. Card says it was checked by live llama-server smoke testing only and has not been evaluated on public leaderboards. The GGUFs do not include the per-layer n-gram (engram / PLE) table, which is loaded separately with `--ple`: Q8_0 21.8 GB from banyohavlusu23/Qwen4-35B-A3B-PLE-Q8_0-GGUF, or IQ4_NL 11.5 GB from unsloth/Qwen4-35B-A3B-GGUF.
- Links: Hugging Face https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF ; dataset https://huggingface.co/datasets/DSFFGFG456/fable-5-coding-and-debugging-traces (CC-BY-4.0) ; PLE Q8_0 https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-PLE-Q8_0-GGUF ; Unsloth base quants https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF ; base model https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: Apache 2.0 (HF card); ungated.
- Size/hardware: GGUF Q8_0 39.55 GB, Q6_K 30.50 GB, Q4_K_M 22.00 GB, IQ4_XS 19.66 GB, Q3_K_M 17.41 GB, IQ2_XS 14.68 GB, IQ2_XXS 13.70 GB, plus the separate engram table; BF16 LoRA adapter_bf16.safetensors 76.7 MB. Q8_0, Q6_K, IQ2_XS and IQ2_XXS (added Dec 13 2026) were made by merging the adapter into Unsloth Qwen4-35B-A3B GGUF backbones. Needs a llama.cpp build with Qwen4 support and `--ple`; the card's example uses `-ot per_layer_token_embd=CPU` to keep the engram table in system RAM, context 65536.
- Release: banyohavlusu23; HF repo created Dec 8 2026, last modified Dec 13 2026 5:57am CT; 6,195 downloads and 110 likes at check time.

### Keep an eye on this

**Semantic Gravity Fields (SGF), SemGrav Inc.**
- Post: https://x.com/swarogan/status/2132071710950085093 (id 2132071710950085093; @swarogan; posted Dec 13 2026 5:14am CT)
- What: training-free replacement for a transformer's KV cache on an unmodified model. SGF keeps a fixed-size field representing the whole history read, writes exact details to an "orbital memory" on disk, and recalls them into context when a later turn needs them. Paper results on Gemma 4 E2B (~2B effective parameters, trained to 128K tokens): resident state about 19 MB at every length from 4K to 4M tokens. 13-task RULER: SGF 87.1 at 128K vs full KV 72.5; past the trained context 83.0 at 256K, 84.6 at 512K, 86.3 at 1M, 80.7 at 2M, 82.4 at 4M, where a full KV cache would need 25.8 GB. Two 20,000-turn conversations (8.4M tokens on Gemma 4 E2B, 9.2M on a second model family) ran with flat memory, speed and hand-checked failure rate. In a four-year, 2M-token conversation with 424 questions, E2B answered 71% correctly with thinking on. SemGrav SDK page: models tested are Gemma 4 E2B, earlier versions on Llama 1B and 8B; SGF answers more slowly than standard memory on a data-center GPU; multi-user serving not built yet; status "Built. Being made production-ready."
- Links: paper https://arxiv.org/abs/2612.17084 ; PDF https://arxiv.org/pdf/2612.17084 ; site https://semgrav.ai/ ; SDK https://semgrav.ai/sdk ; evidence https://semgrav.ai/evidence
- License: proprietary. Terms on the SDK page: evaluation under NDA, then a license; patent pending (paper: "The method described here is patent pending"). No public code repository or model weights found.
- Size/hardware: ~19 MB resident state per conversation on Gemma 4 E2B; orbital memory on disk median 7.3 MB at 4M (paper). Runs on server and laptop GPUs; phones in development (SDK page).
- Release: Curtis Siemens, SemGrav Inc. (Lubbock, Texas); arXiv 2612.17084v1 submitted Dec 10 2026; 27 pages, 3 figures.


## 8pm run (~7:50pm CT, 2026-12-13)

2 new bookmarks, 0 memes. Moodils 1, tech updates 1.

### Moodils

**Basalt-Ampere (dunkman)**
- Post: https://x.com/TeksEdge/status/2131849071715381598 (id 2131849071715381598; @TeksEdge; posted Dec 12 2026 2:30pm CT; video)
- What: community standalone NVIDIA Ampere (sm_86: RTX 3090, RTX 3080, RTX A6000) fork of Basalt-Ada v0.7.2-ada.6, which is built on upstream Basalt (jesdga95/basalt, a local inference engine started as a Strata fork, originally for Blackwell). Local 3-tier engine (VRAM, system RAM, NVMe SSD) with an OpenAI- and Anthropic-compatible server. README: all 10 Basalt model families build on sm_86: Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash, Qwen3.8-27B, Qwen4-35B-A3B, Qwen3.6-35B-A3B, Hy4-flash, Inkling 2 Mini, ERNIE-5.5-Flash, Gemma 4, GLM-5.3-Flash. Adds standalone sm_86 and native sm_89 CUDA kernels, hybrid k8v4 paged KV streaming, opt-in Looped-Qwen4-35B-A3B sidecar (`--loop`), memory trim, legacy pack backfill. Ampere limits (README): standard GGUF-converted packs and NVFP4 are supported on sm_86; packs relying on hardware FP8 tensor cores (hc_fp8, fp8_a8_gemm, prefill fp8, mxfp8) require Ada/Blackwell (sm_89+). Default branch `ampere-sm86`; `main` tracks Basalt-Ada.
- Developer RTX 3090 (24 GB) benchmarks, Qwen4-35B-A3B, 65K context, dynamic vision on Basalt-Ampere: UD-IQ3_XXS, llama.cpp (MTP n2) vs Basalt-Ampere (DFlash 2): decode avg 151.5 vs 220.0 t/s (+45%); reasoning (think) decode 171.3 vs 369.1 t/s (2.15x); prefill 1K/23K 4,609/4,666 vs 5,726/6,112 t/s; 4-stream concurrent 291.9 t/s; vision 40/50 vs 42/50; VRAM 20.4 GB vs 21.9 GB. UD-Q3_K_XL: decode avg 153.8 vs 162.3 t/s (+6%); think 189.0 vs 253.8 t/s (+34%); 23.6 GB VRAM + 0.9 GB RAM. Peak coding throughput on UD-IQ3_XXS 301 t/s.
- Links: repo https://github.com/dunkman/Basalt-Ampere ; release https://github.com/dunkman/Basalt-Ampere/releases/tag/v0.7.2-ampere.1 ; Basalt-Ada https://github.com/KurrynDev13/Basalt-Ada ; upstream Basalt https://github.com/jesdga95/basalt ; Basalt site https://basaltllm.com ; Qwen4-35B-A3B Basalt packs https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt ; base model https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: MIT (Basalt-Ampere, Basalt-Ada, upstream Basalt). Qwen4-35B-A3B-Basalt packs: Apache 2.0.
- Size/hardware: release assets basalt-v0.7.2-ampere.1-linux-x64.tar.gz and basalt-v0.7.2-ampere.1-windows-x64.zip, plus SHA256SUMS.txt. Build requirements: Linux x86-64 (AVX2/AVX-512) or Windows 10/11 x64, NVIDIA Ampere or Ada GPU, CUDA 13, CMake 3.24+, Ninja, GCC 13+ or VS 2022+, Python 3.12+. Benchmark config used 21.9 GB VRAM on a 24 GB RTX 3090. Basalt .basalt packs for Qwen4-35B-A3B: NVFP4 34.4 GB, MXFP8 61.9 GB (the Ampere README says the benchmarks used Unsloth GGUF-converted packs).
- Release: dunkman; repo created Dec 9 2026 5:41pm CT; first release v0.7.2-ampere.1 published Dec 11 2026 2:10pm CT; 30 GitHub stars at check time. Upstream Basalt latest v0.7.3 (Dec 10 2026 7:54pm CT).

### tech updates

**Strata with NVIDIA Qwen3.8-Flash NVFP4 and Unsloth BF16 PLE (@unbug)**
- Post: https://x.com/unbug/status/2132171249849975293 (id 2132171249849975293; @unbug; posted Dec 13 2026 11:50am CT; video; quotes the author's earlier post https://x.com/unbug/status/2132095348621611519, filed in the noon run)
- What: post says that in Strata, NVIDIA's Qwen3.8-Flash NVFP4 can use Unsloth's BF16 PLE (per-layer n-gram embedding table), and that quality and speed are balanced; the video shows the model's eyes following the mouse. No numbers in the post text. Earlier in the quoted thread, @unbug replied "UD Q8 + UD BF16 PLE" (https://x.com/unbug/status/2132138035122962852). Strata docs (docs/NVFP4.md): the NVFP4 checkpoints change only the routed experts, the conversion leaves out the 51.2e9-value PLE table, and the engine loads the table separately with `--ple-gguf`; setup offers NVIDIA's version as the pack Maximilian228/Qwen3.8-Flash-Next-NVIDIA-NVFP4-Strata, which ships `ple-fp8.gguf` (51.2 GB).
- Links: Strata https://github.com/Niko1221/Strata ; NVFP4 docs https://github.com/Niko1221/Strata/blob/main/docs/NVFP4.md ; NVIDIA checkpoint https://huggingface.co/nvidia/Qwen3.8-Flash-Next-NVFP4 ; Strata NVIDIA NVFP4 pack https://huggingface.co/Maximilian228/Qwen3.8-Flash-Next-NVIDIA-NVFP4-Strata ; Unsloth GGUF repo with engram tables https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF (engram/Qwen3.8-Flash-Next-engram-BF16.gguf_file) ; Unsloth guide https://unsloth.ai/docs/models/qwen3.8-next ; base model https://huggingface.co/Qwen/Qwen3.8-Flash-Next
- License: Strata MIT. nvidia/Qwen3.8-Flash-Next-NVFP4 and the Maximilian228 NVIDIA NVFP4 Strata pack: NVIDIA Open Model License. Unsloth Qwen3.8-Flash-Next GGUF and base model: Qwen Community License 1.0.
- Size/hardware: Unsloth BF16 engram table 102.4 GB (Q8_0 54.4 GB, Q5_1 38.4 GB, IQ4_NL 28.8 GB), read from disk. Strata NVIDIA NVFP4 pack total about 128.8 GB including ple-fp8.gguf. nvidia/Qwen3.8-Flash-Next-NVFP4 weights about 132.7 GB. Strata NVFP4 needs an NVIDIA card (docs).
- Release: Strata by Niko Veit (Niko1221); latest release v0.2.30 published Dec 12 2026 1:29pm CT. nvidia/Qwen3.8-Flash-Next-NVFP4 created Sep 1 2026 (CT), last modified Sep 5 2026.


## Midnight run (~11:55pm CT, 2026-12-13)

3 new bookmarks, 0 memes. Keep an eye on this 2, For Workbench 1. @Steady_Alex had 198 bookmarks. Two of the new items (PHOTON test, Plumb) were posted Dec 12 2026 evening CT and had not been filed by the earlier Dec 13 runs.

### Keep an eye on this

**SoloSpec (NVIDIA Research)**
- Post: https://x.com/bebuu_ai/status/2132245429672927303 (id 2132245429672927303; @bebuu_ai; posted Dec 13 2026 4:45pm CT; image is the paper's RTX PRO 6000 Qwen3.8-27B speedup chart)
- What: speculative decoding in which a frozen autoregressive model drafts for itself. A LoRA adapter is switched on so the model drafts a block of tokens in parallel with bidirectional attention; the adapter is switched off and the same weights verify the block causally, keeping the accepted prefix. No separate draft model and no extra drafter KV cache. Adds prediction carry, an expected-accepted-length training objective, a learned LiteTree head that re-scores draft candidates for tree verification, lossy drafting, and a one-pass variant that verifies one block while drafting the next in a single forward pass. Paper: up to 19x fewer drafter parameters than released external drafters; accepts 1.3-2.3x as many tokens per verification as the fastest released drafter. RTX PRO 6000 geometric-mean speedup over autoregressive decoding for Qwen3.8-27B: 3.15x one-pass, 3.07x two-pass (DFlash2 2.67x, MTP 2.05x, DSpark 1.94x). DGX Spark mean for Qwen3.8-27B one-pass: 3.65x. SGLang two-pass on one GB200, 71 SPEED-Bench coding prompts, batch size 1: 168.29 to 541.88 decode tok/s (3.22x), 10.24 completion tokens per round. The post's "1,016 tokens/sec" figure for one-pass Qwen3.8-27B on GB300 was not found in the paper text, model card, or project page.
- Links: project page https://nvlabs.github.io/SoloSpec/ ; code https://github.com/NVlabs/SoloSpec ; paper PDF https://nvlabs.github.io/SoloSpec/downloads/SoloSpec.pdf ; HF collection https://huggingface.co/collections/nvidia/solospec ; Qwen3.8-27B two-pass adapter and LiteTree head https://huggingface.co/nvidia/Qwen3.8-27B-SoloSpec ; Nemotron-3.5-Lightning-30B-A3B https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec ; DiffusionGemma-26B-A4B https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec ; NVFP4 target https://huggingface.co/nvidia/Qwen3.8-27B-NVFP4 ; SGLang two-pass guide https://github.com/NVlabs/SoloSpec/blob/main/serving/sglang_qwen38/README.md ; SGLang one-pass guide (local adapter and head) https://github.com/NVlabs/SoloSpec/blob/main/serving/sglang_qwen38_onepass/README.md ; training recipes https://github.com/NVIDIA/Model-Optimizer/pull/3712 ; SPEED-Bench https://huggingface.co/datasets/nvidia/SPEED-Bench
- License: code MIT (NVIDIA-original source; third-party patch terms in THIRD-PARTY.txt). nvidia/Qwen3.8-27B-SoloSpec: NVIDIA Open Model Agreement. nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec: Apache 2.0. nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec: OpenMDW 1.1.
- Size/hardware: Qwen3.8-27B two-pass: rank-128 LoRA adapter 92,274,688 parameters (adapter_model.safetensors 369 MB, float32) plus LiteTree head 8,279,929 parameters (33 MB). DiffusionGemma adapter_model.safetensors 1.47 GB; Nemotron-3.5-Lightning adapter 1.17 GB plus tree head 18 MB. Project page lists a Qwen3.8-27B one-pass adapter of 402M parameters (post says 404M); the HF collection lists the three checkpoints above, and the Qwen3.8-27B repo holds only the two-pass files. Model card hardware: NVIDIA Blackwell, Linux. SGLang guides use one GB200 (Linux arm64, Docker). Paper benchmarks on RTX PRO 6000, GB300 and DGX Spark. Two-pass PyTorch reference uses the BF16 target on one CUDA GPU.
- Release: NVIDIA Research; contributors include Pavlo Molchanov, Ali Taghibakhshi, Gongfan Fang, Yonggan Fu, Shih-Yang Liu, Jindong Jiang and Jan Kautz. GitHub repo created Dec 3 2026 3:08pm CT; paper PDF dated Dec 6 2026, 27 pages; Qwen3.8-27B model card release date Dec 12 2026 (HF repos created Nov 9 2026, last modified Dec 13 2026 10:13pm CT); 49 GitHub stars at check time. Project page: checkpoints for Qwen3.6-35B-A3B, Qwen3-8B, Qwen3.5-9B, Gemma-4-31B, Gemma-4-26B-A4B, Nemotron-3.5-Super-VL-120B-A12B and Inkling-2-Mini marked "Coming soon".

**PHOTON-inspired prompt compression test on Qwen4-35B-A3B (@ItsmeAjayKV)**
- Post: https://x.com/ItsmeAjayKV/status/2131967011668590885 (id 2131967011668590885; @ItsmeAjayKV, "AJ"; posted Dec 12 2026 10:18pm CT; Japanese; quotes the author's earlier post https://x.com/ItsmeAjayKV/status/2131943064709279981, Dec 12 2026 8:43pm CT: "無謀かもしれないけど、まずはPHOTONから始めてみます！", screenshot of a Codex workspace named photon-study)
- What: the author says they tried some ideas from the PHOTON paper on Qwen4-35B (Q4) and that, in a 128K-context test, time until the reply starts fell by 98.3%. Attached chart, "PHOTON / INDEPENDENT TEST", Qwen4-35B-A3B UD-Q4_K_M, 128K context, RTX PRO 6000 Blackwell: Full, 131,054 model input tokens, 12.935 s; Combined, 2,030 model input tokens, 0.217 s; median of 3 single requests per mode; "Early results"; "Combined mode uses prompt compression". Later post by the same author, Dec 13 2026 7:28am CT, https://x.com/ItsmeAjayKV/status/2132105371636654106, shows a cropped slide: at 512K context, Normal GPU 70.95 seconds, PHOTON CPU 10.53 seconds, PHOTON GPU 0.25 seconds.
- PHOTON: "Parallel Hierarchical Operation for TOp-down Networks", hierarchical autoregressive language model with multi-resolution latent streams; arXiv 2512.20687 (v1 Dec 22 2025, v2 Jan 8 2026), ACL 2026 Long Paper #1778; authors Yuma Ichikawa, Naoya Takagi, Takumi Nakagawa, Yuzi Kanazawa, Akira Sakai (Fujitsu, RIKEN AIP, Institute of Science Tokyo, Tokai University per secondary sources). Paper https://arxiv.org/abs/2512.20687
- Links: base model https://huggingface.co/Qwen/Qwen4-35B-A3B (Apache 2.0). No public code repository or model page for the author's PHOTON implementation was found; the author's HF account lists HimAJ/Qwen4-35B-A3B-abliterated-UD-GGUF-backup and HimAJ/asripa-emotion-detection.
- License: not stated for the author's implementation.
- Size/hardware: chart hardware RTX PRO 6000 Blackwell; model file Qwen4-35B-A3B UD-Q4_K_M.
- Release: independent test by @ItsmeAjayKV, posted Dec 12-13 2026.

### For Workbench

**Plumb (Exploit-Garbage)**
- Post: https://x.com/ZryMiller/status/2131990160741138893 (id 2131990160741138893; @ZryMiller; posted Dec 12 2026 11:50pm CT; two images are screenshots of the GitHub README)
- What: open-source multi-agent vulnerability research orchestration system built on Codex CLI, for authorized closed-source, privately deployed products. README: deploys the real target service in an isolated lab host (container or VM), then runs deployment, artifact extraction, bytecode/binary code restoration, multi-protocol API surface mapping, static auditing, dynamic probing, exploit chaining, PoC authoring, independent review and reporting. 51 specialized agents: 1 conductor orchestrator plus 50 domain specialists. Findings are tied to host-observed receipts and SHA-256 hashes; key findings pass independent falsification or clean-room blind replay. Sessions store full reasoning and execution traces (expert-trace/v1). README states the team has disclosed 180 vulnerability advisories on closed-source enterprise software and network/ICS appliances, 15 with confirmed CVE identifiers and 120+ in the CVE assignment queue. README invites LLM developers and research teams to partner on verified research trajectories as training data.
- Links: repo https://github.com/Exploit-Garbage/Plumb ; release v1.0.0 https://github.com/Exploit-Garbage/Plumb/releases/tag/v1.0.0 ; docs (EN) https://docs.superhuman.com/@plumb/plumb-official-documentation-english ; docs (CN) https://docs.superhuman.com/@plumb/plumb-official-documentation-chinese ; agent guide https://github.com/Exploit-Garbage/Plumb/blob/main/agent.md ; disclosures https://0day-rubbish.com/blog ; reasoning traces dataset https://huggingface.co/datasets/PlumbDataset/plumb-reasoning-traces (349 sessions)
- License: Apache 2.0.
- Size/hardware: Python 3.13+ linked against SQLite 3.51.3 or newer, plus a configured Codex CLI; Node.js/npm optional for the local Web console. Native Linux/macOS; Windows via WSL (Ubuntu 24.04). Model provider must be an OpenAI Responses HTTP/SSE endpoint (custom base_url supported). Lab host reached over SSH.
- Release: Exploit-Garbage (GitHub organization); repo created Dec 12 2026 6:06am CT; initial commit "Initial open-source release of Plumb v1.0.0" Dec 12 2026 10:26am CT; release v1.0.0 published Dec 12 2026 10:50am CT; 476 GitHub stars at check time.

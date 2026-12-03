# Steady_Alex bookmarks, 2026-12-02

Baseline: all 19-digit post ids in iris/ notes. Account @Steady_Alex (default X connector). Folders: Keep an eye on this, tech updates, Moodils, Cool tech to try, TL;DR?, Memes, Cyber. Total bookmarks 199; 4 new this run (0 memes).

## Run ~11:50am CT

### Moodils

**Looped Gemma 4 26B (AgentSparko / SeraphimSerapis)**
- Post: https://x.com/AgentSparko/status/2127841196752159140 (Dec 1 2026, 1:04pm CT)
- Hugging Face: https://huggingface.co/seraphimserapis/Looped-Gemma-4-26B-A4B-it (v0.1-pilot, MLX adapter, 54 MB, created Dec 1)
- Code: https://github.com/SeraphimSerapis/gemmaloop (Apache-2.0)
- Base: mlx-community/gemma-4-26B-A4B-it-OptiQ-4bit; adapter loops a six-layer macro-block up to 3 times; needs the gemmaloop runtime (not stock mlx-lm or transformers). Prior art: jasontitus/loopedqwen (MIT).
- License: Apache-2.0. Reported: 10/30 -> 23/30 on a 30-problem pilot slice, about half the thinking tokens, 1.6x faster per question, over 2x with speculative decoding; trained about 11 min on a MacBook.

**Inkling-2-Mini Hermes harness adapter (yb2698)**
- Post: https://x.com/yb2698/status/2128115932753273095 (Dec 2 2026, 7:15am CT)
- Hugging Face adapter: https://huggingface.co/harness-hub/Inkling-2-Mini-hermes-adapted (LoRA, ~110 MB, Apache-2.0, created Dec 2); collection https://huggingface.co/collections/harness-hub/hermes
- Also: GGUF merged Q8_0 + LoRA (linked from the author's thread); AtomicChat/Inkling-2-Mini-Hermes-Agent-LoRA exists on HF as a separate repo.
- Base model: https://huggingface.co/thinkingmachines/Inkling-2-Mini (Thinking Machines, Apache-2.0, 26.4B params / 3.4B active multimodal MoE looped transformer, 1M context, ~20 GB checkpoint, created Nov 17 2026).
- Reported: trained with TRL AsyncGRPO against Hermes Agent v0.22.6 at high reasoning effort; SWE-bench Pro hard-51 pass@3 72.0% -> 84.0%, output tokens -37%, tool calls -25%; Terminal-Bench 2.1 same accuracy with about 40% fewer output tokens. Serve with vLLM --enable-lora, --max-lora-rank 32.

### tech updates

**Inkling-2-Mini on one RTX 3090 (Morrowmake, TensorFold + FITQ)**
- Post: https://x.com/Morrowmake/status/2128133695169262076 (Dec 2 2026, 8:26am CT)
- Code: https://github.com/Morrowmake/Inkling-2-Mini-RTX-3090-TensorFold (Apache-2.0, created Dec 2)
- Hugging Face: https://huggingface.co/Morrowmake/Inkling-2-Mini-FITQ-2.89bpw-Morrowmake (~10.1 GB, Apache-2.0); drafter Morrowmake/Inkling-2-Mini-DFlash2-FITQ-6.00bpw-Morrowmake (~500 MB); higher-quality 4.70bpw quant: https://huggingface.co/Morrowmake/Inkling-2-Mini-FITQ-4.70bpw-Morrowmake
- Hardware: 1x 24 GB RTX 3090 (sm_86), Linux Docker + NVIDIA Container Toolkit, ~15 GB disk for image + ~11 GB checkpoints, 6 GiB RAM; TensorFold 1.3.7; up to 256K context.
- Reported: decode up to 526 tok/s, prefill up to 10,000 tok/s.

### Keep an eye on this

**V100 HBM2 memory temperature (kamilskowron)**
- Post: https://x.com/kamilskowron/status/2128104554482831400 (Dec 2 2026, 6:30am CT)
- No repo or model; a hardware observation. Core vs memory sensors: nvidia-smi --query-gpu=temperature.gpu,temperature.memory; limits via nvidia-smi -q -d TEMPERATURE.
- Reported: 27B Q8 llama.cpp on a PCIe V100 (blower fan 50%): core 69 C, memory 85 C (rated max) after 4.5 min; at 75% fan memory ~75 C with memory clock 1053 MHz (~15% faster generation, no ECC errors); 100% only 2 C cooler. Memory clock tool credited: v100-unlock (FBR-ROM, arikamidotnet; FBR-RAM-Downloader on GitHub).



## Run ~7:50pm CT (Dec 3 01:47 UTC fire) — @Steady_Alex bookmarks 199 total, 4 new, 0 memes

New bookmark folder seen: "TL;DR?" (id 2120724434252087715, 1 item). Folders now: Moodils, Keep an eye on this, tech updates, Cool tech to try, TL;DR?, Memes, Cyber.

### Moodils

**SubQ Savant 1.4 (Subquadratic)** — post https://x.com/alex_whedon/status/2128158992551587996 (2128158992551587996, @alex_whedon, Dec 2 2026)
- Hosted reasoning model, preview; 4M-token context (shared input/output); sparse-attention architecture. Model IDs subq-savant-1.4 / subq-savant-latest.
- Official: https://subq.ai/introducing-subq-savant ; docs https://docs.subq.ai/using-the-api/models/ ; API https://docs.subq.ai/endpoints/chat-completions-api/ (POST https://api.subq.ai/v1/chat/completions); FAQ https://docs.subq.ai/using-the-api/savant-faq/ ; press: https://siliconangle.com/2026/12/02/subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reasoning-to-agents/
- Pricing: $0.10/M input, $0.50/M output, $0.01/M cached input, flat across context length; reasoning always on, billed as output. Post: first 10K sign-ups get $15 free tokens.
- Stated figures: 386 tok/s output; first token 10.28 s at 1M, 45 s at 4M; RULER 92.6% at 4M; DeepSWE 66.4%; AA-LCR 84.5%; LongBench V2 68%; Fin-RATE 52.2%.
- Open weights: none found (hosted API only). Released Dec 2 2026.

**Forma (wrong-nebula/forma)** — post https://x.com/WrongNebula/status/2128203228391395390 (2128203228391395390, @WrongNebula, Dec 2 2026)
- Code: https://github.com/wrong-nebula/forma — pure-Rust headless 3D polyhedral modeling engine for AI agents (CLI, WASM, MCP server); declarative "Forma-Pipe" language. License: GPL-3.0.
- README: ~1.7 MB native / ~0.8 MB WASM binary (post says 1.1 MB); vs headless Blender 5.3 953 MB; 16.9 ms vs 1,306.8 ms cold-start eval+GLB export; 6–14 MB RSS vs 223 MB; 3.49x fewer completion tokens (up to 15.5x) over 12 models; MCP schema 789 o200k tokens (4 tools). GPU not needed. HF page: none found.

**Huihui-Inkling-2-Mini-abliterated, GSQ-RCO IQ3_S on PolyStrata** — post https://x.com/cobrax91310/status/2128032505492066405 (2128032505492066405, @cobrax91310, Dec 2 2026)
- Model (HF): https://huggingface.co/huihui-ai/Huihui-Inkling-2-Mini-abliterated-GGUF (GSQ-RCO/ folder: IQ2_S 8.99 GB, IQ3_XXS 10.6 GB, IQ3_S 11.4 GB; folder 42.2 GB). Abliterated from thinkingmachines/Inkling-2-Mini (layers 8–12 ablated, experts untouched); GSQ-RCO quants derive from https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF. Other abliterated GSQ-RCO GGUF: https://huggingface.co/onemunanoyo/Inkling-2-Mini-GSQ-RCO-Abliterated-GGUF
- Engine: https://github.com/simplexai-labs/PolyStrata (v0.2.20-poly.x; built on Strata, uses parts of llama.cpp/ggml); DFlash2 drafter (https://huggingface.co/incoai/Inkling-2-Mini-DFlash2) merged in PR #358 (issue #339).
- Post benchmark (DFlash2 + FP8 KV, 8.9 GiB VRAM budget, max_tokens=1024): RTX 5080 16 GB 256.5–276.7 tok/s, 3,270.7 tok/s prefill peak; RTX 4060 Ti 16 GB 130.0–139.9 tok/s, 1,370.5 tok/s prefill peak; 86–95% draft accept; 20 s cold start, 3.1 s TTFT.
- License: not confirmed on the HF page fetched.

### TL;DR?

**Perplexity autonomous-attacker disclosure** — post https://x.com/AravSrinivas/status/2128185898470908147 (2128185898470908147, @AravSrinivas, Dec 2 2026)
- Perplexity blog (Dec 2 2026): https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker — an autonomous LLM-driven (Cairn-based) agent targeted Perplexity late Oct–early Nov 2026 to obtain cloud/Bedrock credentials; peak Nov 2: ~48,000 requests in 13 min (~28,000 guessed API routes); Perplexity reports all attempts blocked, no credentials or internal data accessed.
- Coverage: https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/ ; https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/ ; https://www.bastionzero.com/blog/autonomous-ai-agent-attack-perplexity-cloud-credentials


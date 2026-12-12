# Steady_Alex bookmarks, 2026-12-12

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## Noon run (~11:50am CT, 2026-12-12)

9 new bookmarks, 0 memes. Moodils 4, tech updates 2, Cool tech to try 1, For Workbench 2.

### Moodils

**Inkling 2 Mini Base (Thinking Machines Lab, @thinkymachines)**
- Post: https://x.com/pratikg/status/2131531032260497860 (quotes https://twitter.com/thinkymachines/status/2131512385060155713)
- What: base (pretrained-only, no chat template) checkpoint from which Inkling 2 Mini was post-trained. 26.4B-parameter looped Mixture-of-Experts, 3.4B active per token (5.4B across three passes), 512K context. Announced Dec 11 2026. Also on Tinker (sampling, LoRA fine-tuning).
- Links: https://thinkingmachines.ai/news/inkling-2-mini-base/ ; model card https://thinkingmachines.ai/model-card/inkling-2-mini-base/ ; Hugging Face https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base ; post-trained sibling https://huggingface.co/thinkingmachines/Inkling-2-Mini
- License: Apache 2.0. Size per post: ~20 GB; post says it should run on a 64 GB Mac.

**Kanana-2-o-1.3b (Kakao Corp.)**
- Post: https://x.com/TeksEdge/status/2131501780374827296
- What: on-device omnimodal model (text, image, audio in; text out), Korean and English. ~1.53B parameters (LM 1.29B from kanana-2-1.3b-instruct, vision encoder 98.7M, audio encoder 122M, projectors 6.8M and 11M); 4-bit weights ~1.16 GB; optional DFlash2 speculative-decoding draft model 259M. Features: streaming speech-to-text, Korean/English speech translation, multi-speaker transcription (up to 7 speakers, recordings up to 20 min), tool calling from typed or spoken requests. Weights released Dec 11 2026.
- Links: Hugging Face https://huggingface.co/kakaocorp/kanana-2-o-1.3b ; base LM https://huggingface.co/kakaocorp/kanana-2-1.3b-base
- License: KananaOpenLicense (weights).
- Post-quoted benchmarks (Kakao published, vs Liquid AI LFM3-Omni-2B): MMMU 42.44 to 45.11; MathVista 62.50 to 68.30; ScienceQA 83.50 to 92.08; RealWorldQA 66.54 to 69.80; OCRBench 80.60 to 84.10; LibriSpeech clean WER 2.59% to 2.26%; MMAU-mini 55.20 to 68.50; BFCL v3 Live 71.12 to 71.52; BFCL v3 Multi-turn 14.50 to 10.13.

**DeepSeek V4.1 Flash 1017 uncensored (post author id 1555661341914198016)**
- Post: https://x.com/i/status/2131554630135935245 (links to a model page via t.co; target not resolved). Post says it needs two DGX Sparks.
- What: abliterated (refusal-removed) builds of deepseek-ai/DeepSeek-V4.1-Flash-1017 (base model MIT license, https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017). Candidate builds found on Hugging Face (not confirmed which one the post links): https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1017-Uncensored (directional ablation; FP8/FP4, 510 GB, 763B params shown; model card MMLU 87.89% vs 88.16% original, harmful requests fully answered 37/48 vs 9/48; MIT license kept; model card tested on 8x H200) ; https://huggingface.co/MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored ; https://huggingface.co/ezolabs/DeepSeek-v4.1-v1017-Flash-EZO-UNCENSORED ; https://huggingface.co/dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8

**Token-alpha top-k trick for Qwen4-35B-A3B MoE (SGLang)**
- Post: https://x.com/i/status/2131757997730734260 (author id 1618273434814881792; replies to original https://x.com/ferosa888/status/2131089970672586929)
- What: raising active experts from k=8 to k=16 on Qwen4-35B-A3B with a per-token scale factor alpha (Eq. 4 of "Watch Your Norms: On Test-Time Expert..." by Ebing and Glavas) with no retraining; post gives alpha = sum(probs of top-r) / sum(probs of original top-k_train) and a proposed flag set `--num-experts-per-tok 16 --moe-topk-norm-calibration token_alpha --moe-k-train 8`. Not yet merged upstream.
- Links: SGLang feature request https://github.com/sgl-project/sglang/issues/57122 (opened Dec 10 2026, open) ; proposed PR https://github.com/sgl-project/sglang/pull/57197 (open) ; model https://huggingface.co/Qwen/Qwen4-35B-A3B
- Source: SGLang is Apache-2.0 (sgl-project).

### Cool tech to try

**Qwen4-35B-A3B top-16 token-alpha result (Chinese-language post, @lxd87257936)**
- Post: https://x.com/lxd87257936/status/2131695511816298567
- What: same technique as above. Post claims accuracy 68.6% to 74.8%, end-to-end time -12%, output tokens -18%, Polyglot 30% to 55%, decode overhead +0.8%; says Eq. 4 from an EMNLP 2026 paper originally targets reducing experts 8 to 4.
- Links: SGLang issue https://github.com/sgl-project/sglang/issues/57122

### tech updates

**Project Maya v1.2.10 (mw00)**
- Post: https://x.com/i/status/2131750926629355796 : Qwen4-35B-A3B FITQ 4.0 bpw on one V100 32GB, up to 125.6 tok/s decode, up to 3,086 tok/s prefill, 128K context, Q8 KV.
- Release: https://github.com/mw00/project-maya/releases/tag/v1.2.10 (published Dec 10 2026) ; repo https://github.com/mw00/project-maya ; FITQ doc https://github.com/mw00/project-maya/blob/main/docs/qwen4moe/FITQ.md
- What: release makes FITQ 4.0 bpw the recommended Qwen4-35B-A3B quant across NVIDIA (Pascal sm_61 to Blackwell), AMD Radeon, Intel Arc and CPU; automatic VRAM placement of most-used experts; tuned V100 decode. FITQ-4.0bpw: 30.2 GB download (single model.fitq), 19.2 GB weights placed, 18.7 GB on GPU when it fits; 2.6 GB without routed experts.

**TRACE Act reaction, OpenFace archive, Unsloth local training (post by @superalesha, https://x.com/superalesha/status/2131766794629083229)**
- What: post says that after the TRACE Act bill (US House, introduced Dec 9 2026; ID registration for downloads of certain foreign AI models from Hugging Face and GitHub), community is building OpenFace, a BitTorrent v2 plus WebSeed archive and HF_ENDPOINT mirror for open models and datasets; says Unsloth released local GGUF training (Qwen4, DeepSeek, Inkling) on 8 GB VRAM; mentions a post-trained open DeepSeek release by Lin Qiao's team (text truncated; not resolved).
- Links: OpenFace https://openface.co ; repo https://github.com/openface-ai/openface ; TRACE coverage https://www.neonrev.com/news/trace-act-safe-ai-act-open-weight-models ; Unsloth GGUF training doc https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training (already filed 2026-12-11, post https://x.com/UnslothAI/status/2131392441144205573)

### For Workbench

**loop (R3DRUN3), autonomous Kubernetes-native offensive-security framework**
- Post: https://x.com/dyp2006dp/status/2131623999130186053
- What: planner agent plus parallel worker agents on kagent with gVisor sandboxes; shared SQLite knowledge graph; MCP tools (Nmap, Subfinder, httpx, Katana, Nuclei); token budget; auto-generated report; model-agnostic (Azure AI Foundry default, OpenAI, Anthropic, local).
- Repo: https://github.com/R3DRUN3/loop ; license: Unlicense (public domain).

**Game-agent "rageprompt" prompt template (post author id 2832427459)**
- Post: https://x.com/i/status/2131783153215766591
- What: long prompt for coding-agent swarms (parallel game variants, 10,000 headless bots for bug finding, property tests from bugs, performance targets, game-feel vocabulary list). No links.

## 2026-12-12 4pm run (appended)

### Cool tech to try

**Betelgeuse v0.10.0 (Betelgeuse-AI), local MoE inference engine**
- Post: https://x.com/i/status/2131766026056372301 (by @TeksEdge)
- What: llama.cpp/ggml-based fork for MoE inference on an RTX 3060 12GB with 16GB system RAM and NVMe. v0.10.0 (published Dec 10 2026) adds Qwen4-35B-A3B GGUF support (UD-IQ4_XS recommended; GSQ-RCO also runs), BasinKV 512K host-backed NVFP4 KV cache, a CLI (betelgeuse models|pull|run|serve|launch), DFlash2 speculative decoding. Release notes: Qwen4-35B-A3B UD-IQ4_XS ordinary 63.3 tok/s, batched coding up to 195.3 tok/s; prefill 2325 tok/s at 16K (legacy path), 2033 tok/s warm at 8K under 512K allocation; 512K capacity validated on RTX 3060 12GB, populated generation validated to 64K. Post figures: UD-IQ4_XS 63.34 / 104.70 (adaptive DFlash2) / 151.48 (peak coding) tok/s; GSQ-RCO IQ3_XXS 69.12 / 149.08 / 195.33 tok/s; ~75 tok/s average in agentic coding at 512K configured context. Post's test hardware: Core i5-12400, single-channel 16GB DDR4, CachyOS.
- Links: repo https://github.com/Betelgeuse-AI/Betelgeuse ; release https://github.com/Betelgeuse-AI/Betelgeuse/releases/tag/v0.10.0 ; draft model Sagittarius-A (5-block DFlash2 draft, MXFP4 GGUF) https://huggingface.co/Betelgeuse-AI/sagittarius-a
- License: MIT (LICENSE file, ggml authors copyright, inherited from the fork).

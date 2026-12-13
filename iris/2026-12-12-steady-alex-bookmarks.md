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

## Evening run (~8pm CT, 2026-12-12)

10 bookmarks re-researched (same posts as the noon and 4pm entries above; adds details and sources), 0 memes. Moodils 4, Cool tech to try 2, tech updates 2, For Workbench 2.

### Moodils

**Kanana-2-o-1.3b omnimodal model (Kakao, via @TeksEdge)**
- Post: https://x.com/TeksEdge/status/2131501780374827296 (Dec 11 2026, 3:30pm CT)
- Novel: Yes — new omnimodal model (text, image, audio in; text out), new release.
- What: Kakao's compact Korean/English omnimodal model. Card: about 1.53B parameters including audio and vision encoders; built on kanana-2-1.3b-instruct with kanana-2-vision-encoder-tiny and kanana-2-audio-encoder-tiny. Handles text chat, image and document understanding, streaming speech-to-text, Korean/English speech translation, multi-speaker transcription (up to 7 speakers, up to 20 minutes, speaker labels and timestamps), and tool calling from typed or spoken requests via the OpenAI `tools` interface. Post states: LM 1.29B, vision encoder 98.7M, audio encoder 122M, 4-bit weights 1.16GB, DFlash2 draft model 259M; compares Kakao's published benchmarks against Liquid AI LFM3-Omni-2B (e.g. MMMU 42.44 vs 45.11, OCRBench 80.60 vs 84.10, LibriSpeech clean WER 2.59% vs 2.26%, MMAU-mini 55.20 vs 68.50, BFCL v3 Live 71.12 vs 71.52, BFCL v3 Multi-turn 14.50 vs 10.13); Transformers and vLLM support.
- Links: https://huggingface.co/kakaocorp/kanana-2-o-1.3b ; blog https://tech.kakao.com/posts/853 ; license file https://huggingface.co/kakaocorp/kanana-2-o-1.3b/blob/main/LICENSE ; third-party GGUF conversions exist on HF, e.g. https://huggingface.co/JunhoKang/kanana-2-o-1.3b-asr-gguf
- License: Kanana Open License (HF license: other).
- Source: kakaocorp; weights released 2026-12-11 (model card News); HF repo created 2026-12-10. Languages: Korean, English.

**Inkling 2 Mini Base (Thinking Machines, via @pratikg)**
- Post: https://x.com/pratikg/status/2131531032260497860 (Dec 11 2026, 5:26pm CT). Quotes https://twitter.com/thinkymachines/status/2131512385060155713
- Novel: Yes — new base model checkpoint (pre-fine-tuning base of the already-released Inkling 2 Mini).
- What: Base (not instruction-tuned) model of Inkling 2 Mini. Thinking Machines' post: released "to enable open research into how model character and alignment are shaped by training"; available on Tinker and Hugging Face. Post (pratikg) states 26.4B total params (5.4B active), 512K context, ~20GB. HF metadata: 26,388,646,440 parameters (BF16, F8_E4M3, U8 tensors), tags moe, image-text-to-text, modelopt; HF repo created 2026-12-09.
- Links: https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base ; instruct model https://huggingface.co/thinkingmachines/Inkling-2-Mini
- License: Apache-2.0.
- Source: thinkingmachines (Thinking Machines Lab), Dec 2026. Earlier filed: Inkling-2-Mini (see 2026-11 notes).

**DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF (AtomicChat, via @sudoingX)**
- Post: https://x.com/sudoingX/status/2131554630135935245 (Dec 11 2026, 7:00pm CT). Post states it takes both of the poster's DGX Sparks to hold it.
- What: AtomicChat's refusal-direction-removed (abliterated) GGUF quantizations of DeepSeek-V4.1-Flash-1017 (763B, 384 experts), built on ISTA-DASLab's GSQ-RCO quantizations. Card: DeepSeek's refusal direction (strength 2.0) projected out of the residual-writing dense tensors (attn_output_b, ffn_down_shexp, engram_wkv); routed experts left as ISTA shipped them; file sizes same as the original. Card states it runs on a single 12 GB GPU with Strata (backbone in system memory, Engram table streamed from SSD). Repo has multiple GSQ-RCO rungs (IQ1_M, IQ2_XS, IQ2_XXS, ...), 15 GGUF files, ~414 GB total in repo; GGUF metadata: architecture deepseek41, context length 1,048,576; HF tags abliteration, refusal-direction, uncensored.
- Links: https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1017-Uncensored-GSQ-RCO-GGUF ; base quant https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1017-GSQ-RCO-GGUF ; original model https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 ; Strata https://github.com/Niko1221/Strata ; sibling repo https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1017-Uncensored-GGUF ; hosted option listed on card: https://aimlapi.com/deepseek-v4-1-flash-1017-uncensored
- License: MIT (HF card; base DeepSeek-V4.1-Flash-1017 also MIT).
- Source: AtomicChat; HF repo created 2026-10-28, last modified 2026-12-10. Downloads 199,686 and 729 likes at fetch. Base: deepseek-ai/DeepSeek-V4.1-Flash-1017 (2026-10-17, ~763B params).
- Not novel: quant/abliteration of a filed model.

**Qwen4-35B-A3B "token alpha" top-k 16 trick (SGLang issue; @AgentSparko thread)**
- Post: https://x.com/AgentSparko/status/2131757997730734260 (Dec 12 2026, 8:28am CT). Quotes original post https://x.com/ferosa888/status/2131089970672586929 (Felipe Rosa: "zero training, zero extra latency.. new accuracy record on qwen4-35b-a3b nvfp4").
- What: Post states raising MoE top-k from default 8 to 16 on Qwen4-35B-A3B with a per-token scale factor alpha (Eq. 4 of "Watch Your Norms") improves quality with no training; proposed SGLang flags `--num-experts-per-tok 16 --moe-topk-norm-calibration token_alpha --moe-k-train 8`; patch point `sglang/srt/layers/moe/topk.py` (TopK). Per-token alpha = sum(probs of top-r) / sum(probs of original top-k_train); post says global alpha regressed at k=16. SGLang issue #57122 (open): feature request by namastex888, opened 2026-12-10, tested on Qwen4-35B-A3B-NVFP4 (k_train 8, 256 routed experts + shared expert) with CUDA graphs. Referenced paper: Ebing & Glavaš, "Watch Your Norms: On Test-Time Expert Reduction in Multilingual MoEs" (EMNLP 2026), arXiv:2612.13386.
- Links: https://github.com/sgl-project/sglang/issues/57122 ; https://arxiv.org/abs/2612.13386 ; https://github.com/sgl-project/sglang ; Qwen4 https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: SGLang repo license not read at fetch. Qwen4-35B-A3B Apache-2.0.
- Source: feature request not merged at fetch (issue open); Qwen4-35B-A3B released 2026-12-03 (HF repo creation) / HF blog Dec 4 2026.
- Not novel: opt-in routing tweak to a filed model.

### Cool tech to try

**Betelgeuse v0.10.0 inference engine (@TeksEdge)**
- Post: https://x.com/TeksEdge/status/2131766026056372301 (Dec 12 2026, 9:00am CT)
- Novel: Yes — new local inference engine (MoE-focused, built on llama.cpp/ggml); v0.10.0 adds Qwen4-35B-A3B support.
- What: Betelgeuse-AI/Betelgeuse: "a custom fork for frontier-scale mixture-of-experts inference on an RTX 3060 with 12 GB VRAM, 16 GB system RAM and local NVMe"; dense compute on GPU, routed experts brought into a bounded VRAM pool on demand. v0.10.0 (Dec 10 2026): Qwen4-35B-A3B GGUF support (UD-IQ4_XS recommended; GSQ-RCO IQ3_XXS also runs), BasinKV host-backed NVFP4 KV cache up to 512K configured context, Sagittarius-A DFlash2 MXFP4 draft (212 MB), CLI `betelgeuse models|pull|run|serve|launch`, OpenAI-compatible server on 127.0.0.1:8080. Requirements per README: Linux x86-64, NVIDIA SM86, driver 580+. Post figures match repo benchmarks (RTX 3060 12GB, i5-12400, 16GB single-channel DDR4): UD-IQ4_XS decode 63.34 / adaptive 104.70 / coding peak 151.48 tok/s; GSQ-RCO IQ3_XXS decode 69.12 / adaptive 149.08 / coding peak 195.33 tok/s; prefill 2325 tok/s at 16K. Repo benchmark doc: 512K BasinKV decode 128.9 tok/s at 8K populated; 512K is allocation ceiling, populated generation validated to 64K (UD). Repo known limitation: GSQ-RCO generation degenerates above 32K populated tokens on the BasinKV long path. Post says ~75 tps averaged in agentic coding with 512K configured context (not found in repo docs read). Earlier versions: v0.8.0 (Nov 28 2026), v0.7.0-alpha-orionis (Nov 26 2026); Inkling 2 Mini native safetensors support.
- Links: https://github.com/Betelgeuse-AI/Betelgeuse ; https://github.com/Betelgeuse-AI/Betelgeuse/releases/tag/v0.10.0 ; https://github.com/Betelgeuse-AI/Betelgeuse/blob/main/docs/benchmarks.md ; https://github.com/Betelgeuse-AI/Betelgeuse/blob/main/docs/models.md ; draft https://huggingface.co/Betelgeuse-AI/sagittarius-a ; models https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF , https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF ; announcement thread on r/LocalLLaMA (u/zyxciss)
- License: MIT (repo); sagittarius-a Apache-2.0; Qwen4-35B-A3B Apache-2.0.
- Source: Betelgeuse-AI (repo created 2026-10-31); v0.10.0 published 2026-12-10 11:53am CT. Post names Strata, Basalt and llama.cpp as other engines.

**Qwen4-35B-A3B top-k 16 token-alpha result (@lxd87257936, Chinese-language post)**
- Post: https://x.com/lxd87257936/status/2131695511816298567 (Dec 12 2026, 4:19am CT)
- What: Post (Chinese) summarizes the same top-k 8 to 16 per-token-alpha routing trick (3 lines of PyTorch, no retraining) from the EMNLP 2026 paper's Eq. 4: states accuracy 68.6% to 74.8%, end-to-end time down 12%, output tokens down 18%, Polyglot score 30% to 55%, decode cost up 0.8%. Images (2) hold charts; not described.
- Links: see SGLang issue https://github.com/sgl-project/sglang/issues/57122 ; https://arxiv.org/abs/2612.13386
- License/Source: figures are the poster's; underlying source is the SGLang issue above and paper. Same item as the Moodils entry (AgentSparko) above; not novel.

### tech updates

**Project Maya v1.2.10 — Qwen4-35B-A3B FITQ 4.0 bpw on one V100 32GB (@PeasantSmith)**
- Post: https://x.com/PeasantSmith/status/2131750926629355796 (Dec 12 2026, 8:00am CT)
- What: Post states up to 125.6 tok/s decode on one V100 32GB, prefill up to 3,086 tok/s, 128K context, Q8 KV, Qwen4-35B-A3B on Project Maya with FITQ 4.0 bpw. Release v1.2.10 (Dec 10 2026, 4:06am CT) notes: Qwen4-35B-A3B (`maya-qwen4moe`) FITQ 4.0 bpw launched across NVIDIA (Pascal sm_61 to Blackwell), AMD Radeon, Intel Arc and CPU; FITQ 4.0 bpw is a 30.2 GB single `model.fitq` file (weights, built-in MTP draft layer, 10.6 GB 4-bit n-gram table kept in RAM); tuned V100 (sm_70) 1/2/3-GPU decode; automatic placement of most-used experts in VRAM; 24 community PRs. Maya description: runs GLM-5.3 (744B), DeepSeek-V4.1-Flash (748B), Inkling 2 Small, MiniMax-M3.1-Flash, GLM-5.3-Flash, Hy4-Flash, Ling-3.2-air, Qwen4-35B-A3B, Inkling 2 Mini on own GPUs from 8 GB VRAM (NVIDIA, AMD, Intel Arc), OpenAI- and Anthropic-compatible API.
- Links: https://github.com/mw00/project-maya ; https://github.com/mw00/project-maya/releases/tag/v1.2.10 ; https://huggingface.co/peasantsmith/Qwen4-35B-A3B-FITQ
- License: MIT (Maya repo); FITQ weights Apache-2.0 (HF tags; base Qwen/Qwen4-35B-A3B).
- Source: mw00 (Maya), v1.2.10 2026-12-10; FITQ quant by peasantsmith (HF last modified 2026-12-11). Not novel (point release of a filed engine).

**TRACE Act (H.R. 11301), OpenFace archive, Unsloth GGUF training, Forge-cyber-1 (@superalesha)**
- Post: https://x.com/superalesha/status/2131766794629083229 (Dec 12 2026, 9:03am CT). Image 1 not described.
- Novel: Yes (Unsloth) — new capability: local LoRA training directly on GGUF models with SSD/RAM/engram offloading.
- Post states (claims, with sourced facts below):
  - TRACE Act: post says it forces passport ID checks on Hugging Face and GitHub downloads with $10,000 fines for individuals. Sourced facts: H.R. 11301, introduced 2026-12-09 by Rep. Josh Gottheimer (D-NJ) with Rep. John Moolenaar (R-MI) as cosponsor, referred to House Energy and Commerce the same day; no vote or action as of Dec 12 (per aiposthub, citing congress.gov). Commerce would, within a year of enactment, require "covered platforms" to collect data before upload/download of "covered models" (models from "foreign entities of concern", or derived by fine-tuning, distilling, merging, quantizing; foundation models above a size Commerce has not set, or designated by Commerce). Downloaders: name, country, affiliation, verified email and phone, payment info if any. Individual uploaders: government ID. Organization uploaders: formation documents, EIN, beneficial-owner identity. Penalties reported: up to $50,000 per violation for platforms, up to $10,000 for users filing false info. The bill names no platform; the sponsors' press release names Hugging Face and GitHub. Reported text does not state "passport" for downloaders (not found in sources read). Text read was Gottheimer's site copy dated Dec 7; congress.gov text not yet posted per aiposthub.
  - OpenFace: post says a permanent archive where open models are stored and downloaded without an account, went viral on Hacker News (Hacker News thread not found in sources read). Sourced: openface.co, "permanent archive for open-source AI"; MIT-licensed protocol, CLI, BitTorrent v2 seeder network and `HF_ENDPOINT` proxy; stores manifests and .torrent metadata only, weights in community swarms plus WebSeeds; GitHub org openface-ai created 2026-12-10, releases v0.3.5 and v0.3.6 on Dec 12 2026; ComputingForGeeks (Dec 11) reports 227 repos / 28.98 TB at test time; 0xzx reports 714 repos. ComputingForGeeks test noted WebSeed downloads redirect to huggingface.co.
  - Unsloth: post says training with an 8GB VRAM GPU for Qwen4, DeepSeek, Inkling, 1-bit to BF16. Sourced (Unsloth announcement Dec 11 2026 and docs): GGUF LoRA training with `offload_layers = "auto"` (GPU, then RAM, then SSD, plus engram offloading) and custom Triton kernels; Qwen4-35B-A3B UD-Q4_K_XL fits in 8GB VRAM with >=32GB RAM; ~16 GB VRAM for DeepSeek-V4.1-Flash UD-IQ1_S, ~19 GB for Inkling-2-Small UD-IQ1_S; NVIDIA, AMD, CPU; LoRAs load in llama.cpp with `--lora`; free Colab T4 and Kaggle 2xT4 notebooks.
  - Forge-cyber-1: Fireworks AI (CEO Lin Qiao) preview, Dec 10 2026: DeepSeek V4.1 Flash post-trained with RL for vulnerability repair; 70.1% pass@1 on CWE-bench v2's 100 public tasks in Fireworks' own evaluation (base 58.25% in their eval, +11.9 pts); Claude Opus 5.5 reported 67.3%; est. $0.073 per attempt vs $1.83 for Opus 5.5 (~1/25th). Per cryptobriefing (Dec 12), access is a verified private preview, no public API endpoint, weights not released (not found on Fireworks page read). Post says "open" model; weights availability: not found.
  - Post also lists models people are hoarding (Qwen4-35B-A3B, DeepSeek V4.1 Flash, GLM-5.3-Flash, Inkling 2 Mini); hoard size 1TB to 32TB per post (not verified).
- Links: TRACE explainers https://www.neonrev.com/news/trace-act-safe-ai-act-open-weight-models , https://opentools.ai/news/trace-act-open-source-ai-model-registration-hugging-face-github-explained ; OpenFace https://openface.co/ , https://github.com/openface-ai/openface ; Unsloth https://github.com/unslothai/unsloth , https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training , https://x.com/UnslothAI/status/2131392441144205573 ; Forge-cyber-1 https://fireworks.ai/research/hardening-our-codebase-with-forge-cyber-1-a-specialized-model-for-vulnerability-repair , https://x.com/lqiao/status/2131174998178177093 ; CWE-bench v2 https://huggingface.co/blog/cwe-bench
- License: OpenFace MIT; Unsloth repo Apache-2.0; Forge-cyber-1 weights not released.
- Source: Unsloth Dec 11 2026; Fireworks Dec 10 2026; H.R. 11301 Dec 9 2026.

### For Workbench

**loop — Kubernetes-native autonomous offensive security framework (R3DRUN3, via @dyp2006dp)**
- Post: https://x.com/dyp2006dp/status/2131623999130186053 (Dec 11 2026, 11:35pm CT)
- What: Repo README: "Autonomous, Kubernetes-native Offensive Security Framework": a planner and a pool of worker LLM agents on a cluster write observations to a shared graph; terminates on verdict or token budget; built on kagent (https://kagent.dev) and its gVisor agent substrate; shipped worker does authorized external security assessment and web recon. Post lists: Planner Agent, parallel Worker Agents, SQLite shared knowledge graph, MCP tool integration (Nmap, Subfinder, httpx, Katana, Nuclei), gVisor sandbox, automated report. README states early development; tested end-to-end on local k3s v1.37 + kagent 1.0.1; Kubernetes >=1.37 badge.
- Links: https://github.com/R3DRUN3/loop ; https://github.com/R3DRUN3/loop/blob/main/docs/status.md
- License: Unlicense.
- Source: R3DRUN3; Python; repo created 2026-12-10. Not novel.

**Prompt list for agent swarms in game development (@poteto)**
- Post: https://x.com/poteto/status/2131783153215766591 (Dec 12 2026, 10:08am CT)
- What: Text post, no links: a set of example prompts for coding-agent swarms on a game project (parallel versions of a game, 10,000 headless bots to find crashes/dupes/clipping with replay seeds, property tests, invariant proofs for a loot and extraction loop, profiling 200 cars to 120fps) followed by a list of game-design terms (favor the shooter, bullet magnetism, hit confirmation, coyote time, input buffering, pity timer, AI director, etc.). No tool, model or release named.
- Links: none. License/Source: not applicable. Not novel.

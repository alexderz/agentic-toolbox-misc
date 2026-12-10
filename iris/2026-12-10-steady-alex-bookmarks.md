# Steady_Alex bookmarks, 2026-12-10

Account @Steady_Alex (default X connector, id 2093905271701590017). Folders: Keep an eye on this, For Workbench, Moodils, Cool tech to try, tech updates, TL;DR?, Memes, Cyber. Times are America/Chicago (CST, UTC-6).

## Morning run (~8am CT, 2026-12-10)

8 new bookmarks, 0 memes. Moodils 3, Cool tech to try 1, For Workbench 4.

### Moodils

**Cohere Transcribe 2 and Transcribe 2 Nano (@cohere)**
- Post: https://x.com/cohere/status/2129946885452615697 (Dec 7 2026, 8:31am CT). Post states Apache 2.0.
- What: open-weight automatic speech recognition models from Cohere and Cohere Labs, released Dec 7 2026. Transcribe 2: 2B parameters; Transcribe 2 Nano: 450M parameters. 14 languages, word-level timestamps, automatic language detection, verbatim or clean transcript mode, also usable as a forced aligner. Conformer-based encoder-decoder. Cohere changelog: Transcribe 2 has 30% fewer English errors than cohere-transcribe-03-2026; Nano is a quarter of the size of the original with lower English WER.
- Hugging Face: https://huggingface.co/CohereLabs/cohere-transcribe-2.0 ; https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
- Official: https://docs.cohere.com/changelog/transcribe-2 ; https://docs.cohere.com/docs/transcribe

**Juice-1 (@skirano, MagicPath)**
- Post: https://x.com/skirano/status/2128907172826288167 (Dec 4 2026, 11:39am CT)
- What: hosted "design taste model" from MagicPath (CEO Pietro Schirano), announced Dec 4 2026. Takes a written brief and produces an HTML page with hosted images. Post claims it outperforms Opus, Fable, Astra and Gemini 4 on the team's own benchmark. Not a replacement general model; described by the author as a design advisor.
- Access: Juice Playground (research preview) https://tryjuice.ai ; API base URL https://api.tryjuice.ai/v1 , docs https://tryjuice.ai/platform/docs/generations (POST /generations, up to 12 jobs pending/processing per account). Manifesto: https://tryjuice.ai/manifesto
- Weights: none found; launch materials offer hosted access only (per https://aiwiki.ai/wiki/juice_1).

**Looped Qwen4 v4.0 (HC-Cascade) for Qwen4-35B-A3B (@0xBakeer)**
- Post: https://x.com/0xBakeer/status/2130938993072050323 (Dec 10 2026, 2:13am CT)
- What: adapter ("phase-gated cascade plug-in") for the base model Qwen/Qwen4-35B-A3B; 36.7 MB BF16 / 72.8 MB FP32 per the author's HF collection; base weights untouched. Post claims: 1.00x KV cache and GDN state out to 262k; native DFlash2 speculative decoding at 81-97 tok/s (about 3x v3.0); 0 tool-call leaks across 325 agent calls; 0 Turn-1 EOS crashes; +3.34 pp macro gain on budget-constrained reasoning (4k-6k); one remaining gap on uncapped 32k coding. Follows v3.0 (Loop4-HC-v3.0).
- Hugging Face: https://huggingface.co/0xBakeer/HC-Cascade-v4.0-Qwen4-35B-A3B ; v3.0 https://huggingface.co/0xBakeer/Loop4-HC-v3.0-Qwen4-35B-A3B ; author https://huggingface.co/0xBakeer ; base model https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: not read at fetch.

### Cool tech to try

**Gemini Decisions API / Gemini Decision 1 (@googledevs)**
- Post: https://x.com/googledevs/status/2120583940247552381 (Nov 11 2026, 12:26pm CT)
- What: hosted Google DeepMind endpoint and model (`gemini-decision-1`) for closed-set decisions (routing, tool selection, safety/policy checks, rubric grading). One shared multimodal input (text, images, audio, video, PDFs; up to 262,144 tokens) with up to 1,000 independent questions per request; question types yes/no (probability 0.01-0.99 plus confidence), single-select (2-255 options), rubric rating (2-255 levels). Single forward pass, zero output tokens billed, 150-250 ms end-to-end latency per Google.
- Pricing: $0.10 per 1M input tokens, $0 output. Access: Gemini API key in Google AI Studio (v1beta, `client.decisions.create`).
- Official: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/ ; https://aistudio.google.com/docs/models/gemini-decision-1
- Weights: none (hosted only).

### For Workbench

**nano-banana-parallax skill (@hqmank post; Google)**
- Post: https://x.com/hqmank/status/2130644581461135540 (Dec 9 2026, 6:43am CT)
- What: agent skill in google-gemini/demolab ("Skills, prompts, and scripts used to build and reproduce Gemini model demos"). Builds scroll-driven 4K (3840x2160) multi-plane 2.5D parallax websites using Gemini Nano Banana 3 transparency and Playwright contrast QA; five-stage workflow, 5-6 scenes. SKILL.md: license Apache-2.0, version 1.0.0. Needs a Gemini API key. Install per post: `npx skills add google-gemini/demolab --skill nano-banana-parallax`.
- Repo: https://github.com/google-gemini/demolab ; SKILL.md https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/SKILL.md

**Map Story Kit (@Bruceisrich)**
- Post: https://x.com/Bruceisrich/status/2129928851094388986 (Dec 7 2026, 7:19am CT)
- What: free downloadable AI skill (44.4 KB "Map Story Collage") for generating vox-style map animations with Claude; download page https://bruce-map-animation.pages.dev (asks for a link to a @bruceisrich post). Scripts included.

**Walzer (@dom_scholz)**
- Post: https://x.com/dom_scholz/status/2130077287785935236 (Dec 7 2026, 5:09pm CT)
- What: "the three.js of audio": songs written as a few lines of JavaScript with mini-notation (similar to Tidal Cycles/Strudel) in a browser live editor; played in apps by a Rust/WASM engine (about 350 KB gzipped WASM plus samples; also Rust crate or C library). AI-first, MIT license. README notes early stage; language may change.
- Repo: https://github.com/DominikScholz/walzer

**"Software factory" techniques list (@poteto)**
- Post: https://x.com/poteto/status/2130046873268334977 (Dec 7 2026, 3:08pm CT)
- What: long X post listing concrete agent-engineering techniques extracted from the author's AI Engineer (AIE) talk (codebase shape, type systems, codemods, pushing agent judgment into deterministic code, evals for rules/skills). Thread reader: https://threadreaderapp.com/thread/2130046873268334977.html ; talk linked in post: https://www.youtube.com/watch?v=O_zcc6Xl12g

## Afternoon run (~4pm CT, 2026-12-10)

5 new bookmarks, 0 memes. Cool tech to try 1, Moodils 2, For Workbench 2.

### Cool tech to try

**Qwen-SVG (@Alibaba_Qwen)**
- Post: https://x.com/Alibaba_Qwen/status/2130971078004724007 (Dec 10 2026, 4:21am CT)
- What: Alibaba Qwen team research system announced Dec 10 2026 ("first take on unifying vision, language, and audio generation, all in pure code"). Images, video, text and audio are written as SVG code: shapes as <path>, text as <text>, motion as transform, audio as quantized <cosine> coefficients decoded in the browser by JavaScript. Technical report shows examples across nine tasks. Per CellCog's Dec 10 write-up: public release is a 23-page paper and README; the repository holds no model weights, code or license file; no model size, training data or benchmark scores published.
- Links: homepage https://qwen.ai/blog?id=qwen-svg&show-html=home ; blog https://qwen.ai/blog?id=qwen-svg ; GitHub https://github.com/QwenLM/Qwen-SVG ; tech report https://github.com/QwenLM/Qwen-SVG/blob/main/Qwen-SVG-tech-report.pdf ; third-party summary https://cellcog.ai/blog/qwen-svg/
- Weights: none published as of Dec 10. License: none stated.

### Moodils

**Qwen4-35B-A3B-Cyber (sergiogmn; post by @TeksEdge)**
- Post: https://x.com/TeksEdge/status/2131086547902476532 (Dec 10 2026, 12:00pm CT)
- What: community-modified Qwen/Qwen4-35B-A3B (35B total / 3B active MoE) with reduced refusal behavior on technical security and offensive-cyber prompts; 84 of 1,466 tensors edited (rank-2 directional projection, layers 8:36); vision encoder unchanged. Post says over 264,000 Hugging Face downloads. Author-reported (Q4_K_M): MMLU-Pro 57.0% vs 55.0% stock; tool calling 98.9% vs 94.4%; LiveCodeBench hard 37.5% vs 40.6%; CyberMetric-500 90.8%; CTIBench MCQ-250 74.8%; CTIBench CVE-to-CWE-100 70.0%. Low-effort refusals 98.1% to 9.6% per model card.
- Hugging Face: https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber (BF16, 57B params listed in safetensors) ; GGUF (Q3_K_M, IQ4_XS, Q4_K_M, Q5_K_M, Q6_K, Q8_0, mmproj, imatrix, 74 MB LoRA) https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF ; MLX 4-bit 32.2 GB, 6-bit 46.0 GB, 8-bit 59.9 GB (on the model page) ; base https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: Apache 2.0, inherited from Qwen/Qwen4-35B-A3B.

**Adaptive-Looped-Qwen4-35B-A3B (@rapidmlx, Rapid-MLX)**
- Post: https://x.com/rapidmlx/status/2130780341887733813 (Dec 9 2026, 3:43pm CT)
- What: test-time latent-depth-scaling adapter for Qwen4-35B-A3B; frozen base weights, 23.9 MB sidecar (11.75M params), loops the middle 16 layers (L12-27) up to 3x (40 to 72 effective layers) with adaptive exit; 1x KV cache. Runs on vLLM, SGLang, Transformers (NVIDIA; out-of-tree plugins; reuses Qwen/Qwen4-35B-A3B-FP8 weights) and Rapid-MLX (Apple Silicon). Post claims up to +20 pts formal logic, +7-8 pts competition math and coding, 10-22% fewer thinking tokens. Model card: 4-bit MLX build is 34.1 GB unified memory, 60-65 tok/s on Apple M3 Ultra, IFEval 84.00% prompt-strict / 89.39% instruction-strict.
- Hugging Face: https://huggingface.co/rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B ; https://huggingface.co/rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX ; base https://huggingface.co/Qwen/Qwen4-35B-A3B
- License: not stated on the fetched model pages.

### For Workbench

**Pentest agent ranking (@isTsNameAlright)**
- Post: https://x.com/isTsNameAlright/status/2131018231238504671 (Dec 10 2026, 7:28am CT)
- What: author's ranking of open-source GitHub pentest agents: 1 Decepticon, 2 Shannon, 3 PentAGI, 4 ARTEX (Baarai), 5 Pentest-Swarm-AI (open-core), 6 Cairn, 7 AIRecon.
- Repos: Decepticon https://github.com/BitterSecurity/Decepticon (autonomous hacking agent for red team) ; Shannon https://github.com/KeygraphHQ/shannon (AI pentester for web apps and APIs; https://keygraph.io/open-source) ; PentAGI https://github.com/vxcontrol/pentagi ; ARTEX https://github.com/BaaRai/ARTEX (AGPL-3.0, community continuation of Autumn-27/ARTEX) ; Pentest-Swarm-AI https://github.com/Armur-Ai/Pentest-Swarm-AI (Go, AGPL-3.0, alpha) ; AIRecon https://github.com/pikpikcu/airecon (Ollama + Kali Docker sandbox, Textual TUI). Cairn repo URL not confirmed.

**Cairn v2 (CyberRadix) tops TsecBench v2 (@dyp2006dp)**
- Post: https://x.com/dyp2006dp/status/2130935905896788017 (Dec 10 2026, 2:01am CT)
- What: Cairn v2 (CyberRadix), by independent researcher @le1xia0, scored 95.86 on Tencent TsecBench v2 (online competition winning score 80.18), using fewer tokens than runners-up. Cairn is an open-source AI pentest framework using a shared-graph (blackboard) state-space search; per author, it fully solved Tencent's 2nd AI Penetration Testing Challenge. Substack post (Dec 9 2026) "From Cairn to ARTEX: I Built the Paradigm - Now Here's How We Stop It" proposes two defense layers: Inline Deception Defense and Proactive Adaptive Defense.
- Links: https://le1xia0.substack.com/p/from-cairn-to-artex-i-built-the-paradigmnow ; https://tsecbench.zc.tencent.com/en/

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

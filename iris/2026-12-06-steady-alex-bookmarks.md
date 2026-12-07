# Steady_Alex bookmarks, 2026-12-06

Account @Steady_Alex (default X connector, id 2093905271701590017, confirmed via get_users_me). Folders: Cool tech to try, Moodils, Keep an eye on this, tech updates, TL;DR?, Memes, Cyber.

Two items filed today, both unfiled (not in any of the named folders). 0 memes.

Times below are America/Chicago (CST, UTC-6).

## Morning run (~7:46am CT)

### Unfiled

**Google design toolkit for coding agents (11 resources, @RealMarvelX)**
- Post: https://x.com/RealMarvelX/status/2129124480827957477 (@RealMarvelX, MAIL; Dec 5 2026, 2:03am CT). Full text via note_tweet. Video (19.0 s, 2160×2700): https://x.com/RealMarvelX/status/2129124480827957477/video/1
- What: a long post listing 11 existing Google resources for agents building UI with Gemini, Antigravity, or Claude Code, covering design systems, frontend skills, animations, accessibility, image generation, and video prompting. All 11 t.co links expanded from note_tweet entities and verified at filing.
- Resources (licenses, stars, and dates from the GitHub API or the official pages at filing; dates CT):

1. Gemini Frontend Design — https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design
   - Skill file: https://github.com/google-gemini/demolab/blob/main/skills/gemini-frontend-design/SKILL.md
   - Repo: https://github.com/google-gemini/demolab (`google-gemini/demolab`). Description: "Skills, prompts, and scripts used to build and reproduce Gemini model demos." README title: Gemini DemoLab, "a library of creative, frontend, and experimental agent skills from the Gemini team."
   - SKILL.md front matter: name `gemini-frontend-design`, author "Google Gemini", origin `gemini-original`, version 1.0.0. Description: design and build polished websites and web apps tailored to the brief; layout, color, typography, custom imagery, and motion.
   - The demolab README Performance section states: "Our evaluations found that users prefer frontend designs generated with this skill over frontend designs with no skills 67% of the time, and 75% of the time against popular third-party frontend design skills." The README also states the skill "has been drafted to get the best out of Gemini 4 models for frontend design."
   - License: Apache-2.0 (repo LICENSE and skill front matter). The README states "This is not an officially supported Google product."
   - Stars: 4,887. Created Oct 20 2026, 5:05am CT. The skill path was added in a single commit on Nov 10 2026, 5:38am CT (`dbb8bb45b2`, "feat: add gemini-frontend-design skill and plugin manifests"). No GitHub releases. Last push Nov 27 2026, 7:47am CT.

2. DESIGN.md specification — https://github.com/google-labs-code/design.md
   - Official spec page (repo homepage; `stitch.withgoogle.com` 302 to): https://stitch.google.com/docs/design-md/specification
   - Repo description: "A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system."
   - License: Apache-2.0. Stars: 29,619. Created Apr 10 2026, 12:54pm CT. First release 0.1.0 (Apr 21 2026, 12:29pm CT). Latest release 0.4.0 (Jul 27 2026, 4:15pm CT): https://github.com/google-labs-code/design.md/releases/tag/0.4.0. Last push Nov 17 2026, 8:55pm CT.

3. Atmospheric Glass — https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md
   - An example DESIGN.md in the same `design.md` repo (Apache-2.0). Added Apr 11 2026, 1:50am CT in commit `f1cd092727` with two other examples (paws-and-paths, totality-festival). The commit message describes it as a weather-app example using glassmorphism and Inter.

4. /extract-design-md — https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md
   - Skill file: https://github.com/google-labs-code/stitch-skills/blob/main/plugins/stitch-design/skills/extract-design-md/SKILL.md
   - Parent repo: https://github.com/google-labs-code/stitch-skills (Apache-2.0, 16,882 stars). Description: "A library of Agent Skills designed to work with the Stitch MCP server." Compatibility stated for coding agents such as Antigravity, Gemini CLI, Claude Code, and Cursor. Homepage (`stitch.withgoogle.com` 302 to): https://stitch.google.com/docs/mcp/setup
   - Skill name `stitch::extract-design-md`. Description: extract a DESIGN.md design system from frontend source code (React, Vue, Svelte, Angular, plain HTML/CSS, or other web frameworks) or from a live website URL.
   - Repo created Jan 16 2026, 11:17am CT. Release v1.0 (May 18 2026, 1:02pm CT): https://github.com/google-labs-code/stitch-skills/releases/tag/v1.0. The extract-design-md path is present from the May 10 2026, 11:18am CT plugin-architecture refactor; last commit on the path Dec 3 2026, 6:16pm CT. Last push of the repo Dec 5 2026, 2:55pm CT.

5. /enhance-prompt — https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-utilities/skills/enhance-prompt
   - Skill file: https://github.com/google-labs-code/stitch-skills/blob/main/plugins/stitch-utilities/skills/enhance-prompt/SKILL.md (same stitch-skills repo, Apache-2.0)
   - Skill name `enhance-prompt`. Description: transforms vague UI ideas into polished, Stitch-optimized prompts.
   - Present from the same May 10 2026, 11:18am CT plugin-architecture commit (only commit on this path).

6. /modern-web-guidance — https://github.com/GoogleChrome/modern-web-guidance
   - Docs (`goo.gle/modern-web-guidance` 302 to): https://developer.chrome.com/docs/modern-web-guidance
   - Description: "Keep your coding agent up to date with the latest web best practices."
   - License: Apache-2.0 for software code; the README states documentation and guide content under `guides/` is CC-BY-4.0.
   - Stars: 29,331. Created Mar 23 2026, 12:49pm CT. Latest release v1.0.3 (Nov 30 2026, 8:55am CT): https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.3. Last push Dec 2 2026, 1:52pm CT.

7. /a11y-debugging — https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/main/skills/a11y-debugging
   - Skill file: https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/skills/a11y-debugging/SKILL.md
   - Parent repo: https://github.com/ChromeDevTools/chrome-devtools-mcp (Apache-2.0, 61,196 stars). Description: "Chrome DevTools for coding agents." Docs: https://developer.chrome.com/docs/devtools/agents
   - Skill name `a11y-debugging`. Description: uses Chrome DevTools MCP for accessibility debugging and auditing based on web.dev guidelines (semantic HTML, ARIA labels, focus states, keyboard navigation, tap targets, and color contrast).
   - Repo created Sep 11 2025, 5:39am CT. The skill path was added Feb 20 2026, 6:34am CT (`b0c6d042e4`). Latest release chrome-devtools-mcp v1.15.0 (Dec 2 2026, 6:51am CT): https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.15.0. Last push Dec 3 2026, 9:55am CT.

8. Nano Banana guide — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
   - Google Cloud Blog, "The ultimate Nano Banana prompting guide," March 5, 2026. Authors listed: Khulan Davaajav (Product Marketing Manager, Google Cloud) and Hussain Chinoy. Covers prompting for Nano Banana image-generation models (Gemini 3.1 Flash Image / Nano Banana 2 and Gemini 3 Pro Image / Nano Banana Pro), including generation, editing, web-search-backed images, text rendering, and camera/lighting direction.

9. Veo 3.1 guide — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
   - Google Cloud Blog, "The ultimate prompting guide for Veo 3.1," October 15, 2025. Same listed authors. The post states Veo 3.1 is stable and generally available for production on Vertex AI, and covers cinematography, audio, image-to-video, ingredients-to-video, first-and-last-frame transitions, and workflows with Gemini 2.5 Flash Image (Nano Banana).

10. Google's AI-era visual identity — https://design.google/library/google-ai-era-visual-identity
    - Google Design article, title "Designing Google for the AI Era" (heading "Google in the AI Era"). Description: "Explore how Google crafted a unified visual language for the AI era, blending hue-shifted colors, dynamic icons, and refined typography." Words: Maggie Zhang. The article page does not state a publication date.

11. Learn Responsive Design — https://web.dev/learn/design
    - Google web.dev course, title "Learn Responsive Design." og:description: "A course exploring all aspects of responsive design. Learn how to make sites that look great and work well for everyone."

- Size/hardware: not stated (skills, docs, and blog posts; no model weights in the list).
- Release/source: post Dec 5 2026, 2:03am CT; the 11 resources are existing Google repos and pages (dates above).

**"20 open-source repositories" for an AI game studio (@RealMarvelX)**
- Post: https://x.com/RealMarvelX/status/2129108022362309051 (@RealMarvelX, MAIL; Dec 5 2026, 12:58am CT). Full text via note_tweet. Video (10.0 s, 1920×1440): https://x.com/RealMarvelX/status/2129108022362309051/video/1
- What: an English-language list of the same 20 open-source repos previously filed from @double_burger_2 in the Afternoon run section of [iris/2026-12-04-steady-alex-bookmarks.md](2026-12-04-steady-alex-bookmarks.md) ([PR #64](https://github.com/alexderz/agentic-toolbox-misc/pull/64)). The 20 t.co links expand to the same GitHub repos, in the same order and the same five groups (game-dev skills and workbenches 1–6, engine and modeling MCPs 7–10, engines, physics, and frameworks 11–14, 3D assets, effects, and music 15–18, automated playtesting and modding 19–20). No repos differ.
- Item 18's t.co expands to https://github.com/ACE-Step/ACE-Step-1.5, which returns HTTP 301 to https://github.com/ACE-Music/ACE-Step-1.5, the URL already recorded in that earlier note. GitHub serves both paths as the same repository (`ACE-Music/ACE-Step-1.5`, MIT, 15,556 stars at this filing).
- Release/source: post Dec 5 2026, 12:58am CT. The earlier list post is https://x.com/double_burger_2/status/2128762823241277481 (Dec 4 2026, 2:06am CT).

## Afternoon run (~3:45pm CT)

New folder seen: "For Workbench" (1 item). 3 new bookmarks, 0 memes. Times America/Chicago (CST).

### For Workbench

**Forge v0.1.0 (Rust compiler backend and Cargo wrapper, @zeroxtlt)**
- Post: https://x.com/zeroxtlt/status/2129259504483119604 (video: https://x.com/zeroxtlt/status/2129259504483119604/video/1)
- What: "drop-in Cargo replacement & Rust compiler backend written 100% in Rust with 0 MB of LLVM." Post claims: 42x faster builds across git worktrees (shared cache), 3.1x less CPU on cold builds, 20-52% smaller binaries, 18+ cross-compile targets built in (no Docker/GCC), compiled rustc itself (72 s, 89 MB vs 232 MB). Post says "still early."
- Repo: https://github.com/0xtlt/forge (description: Rust-only codegen backend, LLVM replacement, written in Rust, aarch64-apple-darwin first). Site: https://forge.prismsdk.dev/
- License: Apache-2.0 (repo files LICENSE-APACHE and LICENSE-MIT; post says MIT / Apache-2.0). Stars 253. Created Nov 14 2026, 11:57am CT.
- Releases: v0.1.0 Dec 5 2026, 6:36am CT; latest v0.1.5 Dec 6 2026, 10:52am CT (https://github.com/0xtlt/forge/releases). Nightly channel also published.
- Platforms per README: prebuilt for macOS Apple Silicon and Linux (glibc) x86-64 and arm64; bundles Rust 1.100.1 stable and nightly-2026-11-13 backends.

### tech updates

**Project Maya v1.2.4 (Qwen4-35B-A3B engine maya-qwen4moe, @PeasantSmith)**
- Post: https://x.com/PeasantSmith/status/2129650173135429742 (post covers v1.2.4; the Qwen4-35B-A3B engine first shipped in v1.2.0).
- What: Project Maya local-inference app/engine; maya-qwen4moe runs Qwen4-35B-A3B with all 23 Unsloth GGUF quants (UD-IQ1_S 21.3 GB up to BF16), 256K context suggested, SSD/RAM/CPU offload, own attention kernels, 8-bit KV cache on GPU, MTP and n-gram drafting, vision, tool calls, thinking levels, quality-checked against llama.cpp. NVIDIA (from V100), AMD Radeon (Linux), Intel GPUs per post, and CPU; Linux and Windows. GPU paths labeled preview in v1.2.0 notes.
- v1.2.4 release notes: RTX 30-series kernels by @alesha-pro (PR #1579): on one RTX 3090 (UD-IQ4_XS, 8-bit KV, vs v1.2.2) prompt reading 2.0x (2,000-token) / 2.3x (8,000-token) faster, decode 1.6x faster (2.2x with drafting); V100 32 GB prompt reading 3% faster than v1.2.3.
- Release: https://github.com/mw00/project-maya/releases/tag/v1.2.4 (Dec 6 2026, 12:41pm CT); v1.2.0 https://github.com/mw00/project-maya/releases/tag/v1.2.0 (Dec 5 2026, 8:28am CT).
- Repo: https://github.com/mw00/project-maya, MIT, 3,764 stars, created Oct 6 2026. Setup: `./maya.sh --setup --model qwen4`.
- Hugging Face: https://huggingface.co/peasantsmith/Qwen4-35B-A3B-Maya-GGUF (drafter, n-gram table, vision projector); base quants https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF

### Keep an eye on this

**MFlashKV (MiniMax NVMe I/O engine for SSD KV cache, @RyanLeeMiniMax)**
- Post: https://x.com/RyanLeeMiniMax/status/2129608621751505135 (quotes https://x.com/RyanLeeMiniMax/status/2128500515973783558).
- What: open-source engine letting accelerator kernels read/write 4 KiB blocks on an NVMe SSD, for offloading LLM KV cache from HBM to SSD. Post figures: estimated cost per GB HBM $220, DRAM $10-34, SSD $1.25; in a 768-session MiniMax-M4 replay, SSD-backed KV matched all-HBM at 14.2 ms median per output token.
- Repo: https://github.com/MiniMax-AI/MFlashKV. License MIT. 207 stars. Created Dec 4 2026, 11:13pm CT. No GitHub releases. Paper PDF: https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf
- Requirements per README: C++17; CUDA initiator needs Linux x86-64, Hopper (SM90+) or newer GPU, RoCEv2 NIC supported by DOCA GPUNetIO, DOCA 3.4, CUDA Toolkit; Ascend initiator needs Linux AArch64, Ascend 950 AIV, CANN; SSD host runs the `mflashkv_target.ko` kernel module (takes exclusive control of the selected NVMe controller).
- Related: MiniMax-M4 (open-weight MoE, 2.74T total / 66B active, 1M context, uses MFlashKV SSD offloading): https://github.com/MiniMax-M4/MiniMax-M4 ; technical report https://cdn.jsdelivr.net/gh/MiniMax-AI/MiniMax-M4@main/docs/MiniMax_M4_Technical_Report.pdf

## Evening run (~7:50pm CT)

@Steady_Alex bookmarks: 10 new this run (folders: For Workbench 1, Moodils 4, Cool tech to try 2, Keep an eye on this 1, unfiled 2).

### For Workbench

**ohmyGO (@ataturkoglubora)**
- Post: https://x.com/ataturkoglubora/status/2129504273662964112 (Dec 6 2026, 9:12am CT)
- What: toolkit for AI coding agents working in Go: strict golangci-lint, AST audit gates, real test gates, verified porting; post says zero dependencies and works with Claude Code, Codex, Cursor, Gemini CLI and others.
- Repo: https://github.com/boracomet/ohmyGO (0 stars at fetch; license not shown on the fetched page).

### Moodils

**Cyber-Frost-35B W4A16 (Tech2wild community INT4 quant of Blackfrost AI's Cyber-Frost-35B)**
- Post: https://x.com/Tech2Wild/status/2129662723692667039 (Dec 6 2026, 1:42pm CT)
- What: INT4 (W4A16, experts) quantization with FP8 n-gram table of Blackfrost-AI/Cyber-Frost-35B (Qwen4-35B-A3B base, cyber-focused fine-tune), sized for 2x 24 GB GPUs. Post/card figures: 262 tok/s (400-token greedy answer incl. prefill, 2x RTX 3090, TP2 NVLink, vLLM qwen4 image, DFlash2 drafter), 262K context, 69-scenario agent tool-use eval quality 96.4 (ties stock Qwen4-35B-A3B W4A16 build).
- Hugging Face: https://huggingface.co/Tech2wild/Cyber-Frost-35B-W4A16-FP8PLE (45.7 GB checkpoint; bundled Blackfrost reproduction/evidence folders Apache-2.0). Original BF16: Blackfrost-AI/Cyber-Frost-35B; official FP8 and NVFP4: Blackfrost-AI/Cyber-Frost-35B-FP8, Blackfrost-AI/Cyber-Frost-35B-NVFP4 (huggingface.co).

**Qwengine-Ampere-Looped (@JoelDeTeves, fork of satellitedown/qwengine)**
- Post: https://x.com/JoelDeTeves/status/2129698950525653127 (Dec 6 2026, 4:06pm CT); quotes https://x.com/JoelDeTeves/status/2129666740015759522 (testing a looped adapter slotted into his Qwengine fork).
- What: Ampere-card inference engine variant for looped Qwen4-35B-A3B. Post: rewritten loop kernel, loops only on thinking tokens, wide T=16 speculative verify and 15-token PromptLookup. Figures in post: 632.3 tok/s on a math prompt, 573.6 / 490.2 tok/s decode on multi-turn coding, 1,051.8 tok/s verbatim code edit, 554.8 tok/s aggregate over 4 concurrent requests.
- Upstream repo: https://github.com/satellitedown/qwengine (Apache-2.0, C++20/CUDA, Qwen4-35B-A3B NVFP4, README requires Blackwell sm_120a; created Dec 4 2026). The Ampere fork's own repo URL was not found.

**llamAmpere v0.8.1 (@JakeKAllDay / JakeATX)**
- Post: https://x.com/JakeKAllDay/status/2129654585216119290 (Dec 6 2026, 1:09pm CT)
- What: llama.cpp fork tuned for Ampere (sm_86) GPUs. v0.8.1: Qwen4-35B-A3B speed, DFlash 2 auto-default drafting, automatic GPU KV page cache sizing, 8/10/12 GB small-card memory-fit and streaming overhaul. Post figures: 320+ tok/s with 5,000 prefill at 100k depth on one RTX 3090, 400k on-card context with paged attention to 1M, 340+ tok/s at p=4 / 50k depth, 3x base llama.cpp, 20% lower KLD than Unsloth 4 XS at slightly smaller size; supports jasontitus's looped 35B-A3B.
- Repo: https://github.com/JakeATX/llamAmpere ; release https://github.com/JakeATX/llamAmpere/releases/tag/v0.8.1 (published Dec 6 2026, 1:11pm CT; v0.8.1.1 also listed). License not shown on the fetched page.

**Chinook v0.2.0 (@danexpo)**
- Post: https://x.com/danexpo/status/2129649945871618244 (Dec 6 2026, 12:51pm CT)
- What: CUDA + ROCm HIP speculative GGUF engine for NVIDIA Tesla V100 and AMD RX 6900 XT. Post figures vs llama.cpp (greedy-exact): Qwen4-35B 381 t/s (5.6x), Gemma 4 26B 243 t/s (3.1x), Qwen3.8-27B + DFlash2 145 t/s (5.5x), new Inkling-2 + DSpark and native NVFP4 99 t/s (594B also), plus Qwen3.6-MoE, GLM-4-MoE, Ling-3.2.
- Repo: https://github.com/danexpo/chinook (0 stars at fetch; license not shown; a v0.2.0 release page was not located in search).

### Cool tech to try

**Sous Chef (Hermes video-editing plugin, via @HermesWatcher)**
- Post: https://x.com/HermesWatcher/status/2129637078422221126 (Dec 6 2026, 12:00pm CT; video)
- What: free local video editor where the Hermes agent does the edit: transcript-based rough cuts, text-based editing, voiceover with noise cleanup, zooms, animated titles/lower thirds/callouts, B-roll from a description, burned-in captions, 9:16 export, title/description/thumbnail options, loudness leveling, MP4 export. Adds nine MCP editing tools, a skill and an editor page to Hermes. Runs on the user's computer; Windows is the main tested platform, macOS/Linux less tested; status v1.
- Repo: https://github.com/tonbistudio/sous-chef ; site https://www.souschefcooks.com/ ; Hermes marketplace https://hermes-agent.nousresearch.com/marketplace/sous-chef ; install per README: `hermes plugins install sous-chef`, `hermes plugins enable sous-chef`. License not shown on the fetched page.

**Ming-Image-0.2-Design-Layer (inclusionAI / Ant Ling, tested by @superalesha)**
- Post: https://x.com/superalesha/status/2129585487002124608 (Dec 6 2026, 8:35am CT; video)
- What: 6B DiT open-weight model (MIT per post) that outputs editable RGBA layers/PSDs: general design decomposition, 2D character-rigging decomposition, bbox-guided extraction. Weights 60.7 GiB BF16; HF card recommends 512/1024 resolution, 12 steps, CFG 2.0, BF16, 80 GiB GPU. Poster ran a ~21.6 GB int8_bf16mix quant in ComfyUI 0.47.0 on one RTX 3090 (24 GB) at 12 steps: 12-layer character sheet ~205 s, 7-layer soda ad 109 s, 6-plane bridge 102 s, bbox extraction 68 s; notes TextEncodeMingImageEdit expects key "images.image_1".
- Hugging Face: https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer ; code: https://github.com/inclusionAI/Ming-Image (infer.py --task layer-decompose); demo Space https://huggingface.co/spaces/inclusionAI/Ming-Image-0.2-Design-Layer

### Keep an eye on this

**Qwen4-35B-A3B on Android via BigMoeOnEdge (@TeksEdge)**
- Post: https://x.com/TeksEdge/status/2129728847792791960 (Dec 6 2026, 6:05pm CT)
- What: BigMoeOnEdge (Helldez) streams MoE experts from flash storage and uses the Qualcomm Hexagon NPU for prompt processing. Post figures: Samsung Galaxy S25 Ultra (Snapdragon 8 Elite, 12 GB RAM, Q4_0, 8K ctx, 3.4 GB expert cache): 5.8 t/s gen, 57 t/s prefill; Honor MagicPad 3 Pro (Snapdragon 8 Elite Gen 5, 16 GB, mixed 4/8-bit, 16K ctx, 3.9 GB cache, external cooling): 9.5-11.1 t/s gen, 62 t/s prefill. Post notes Qwen4 is ~56B parameters including 20.5B n-gram embedding parameters, read per-row from storage.
- Repo: https://github.com/Helldez/BigMoeOnEdge ; Qwen4 support from v0.52.0 (Dec 4 2026, 2:50am CT), latest listed v0.53.0 (https://github.com/Helldez/BigMoeOnEdge/releases); catalog Qwen4 build is ggml-org Q4_K_M, 36.0 GB.

### Unfiled

**Cua Driver as local MCP server for Antigravity (@Ryeeebreadotto)**
- Post: https://x.com/Ryeeebreadotto/status/2129227186318053677 (Dec 5 2026, 8:51am CT)
- What: thread on adding Cua Driver (desktop-app computer-use driver) to Google Antigravity as a local MCP server; post says the CLI, desktop app and IDE share one config, walkthrough uses Gemini 4 Argon (Cua docs: Google AI Ultra for that model in Antigravity), macOS needs Accessibility and Screen Recording; cites cua-driver v0.73.0 vs Codex computer use (v0.173.0) comparison: both 3/3, Codex 2 min / 33 calls, Cua ~5 min / 77 calls.
- Links: Google AI Studio guide https://aistudio.google.com/learn/partner-cua-computer-use-gemini ; Cua docs https://cua.ai/docs/cua-driver/guides/gemini ; Antigravity permissions https://antigravity.google/docs/permissions.md ; setup command in guide: `agy mcp add cua-driver "$(command -v cua-driver)" mcp`.

**Quote of @evanotero post on Gemini subscriptions in other harnesses (via @rohit3a)**
- Post: https://x.com/rohit3a/status/2129454287902413037 (Dec 5 2026, 11:54pm CT) quoting https://x.com/evanotero/status/2129387587781673245 (text: "Hmmm what could this be", with a link to https://twitter.com/mweinbach/status/2129371034709266577). @rohit3a's text: Gemini subscriptions can now be used in other harnesses; OpenCode is on the list; asks about Hermes. Linked post content was not retrievable.

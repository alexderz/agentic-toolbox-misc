# Keep an eye on things — running tracker

Weekly sweep (Tuesdays ~10am CT). Covers: (1) X bookmark folder "Keep an eye on this" on @Steady_Alex (the folder name on the account; id 2108226850757480512), (2) microsoft/BitNet, (3) Graphistry / Louie.ai follow-ups. Future weeks add dated lines under each item only when it changed. Full per-item detail lives in the linked notes.

## Entry 2026-11-10 (baseline, first run, ~10:15am CT)

### 1. X bookmarks, folder "Keep an eye on this" (20 posts; API returned ids only, text/dates pulled per id)

Every item below was already filed in a dated bookmark scan. Fields: what / links / license / size-hardware / release.

| # | Post (CT date) | What | Links | License | Size / hardware | Release / source |
|---|---|---|---|---|---|---|
| 1 | @Thom_Wolf, Nov 5 | Hugging Face "The Ultimate MoE Training Handbook": ~70k words, 55 interactive figures, Megatron-LM recipes (experts, all-to-all, routers, aux loss vs loss-free bias, upcycling, serving) | https://x.com/Thom_Wolf/status/2118432475730882627 · https://huggingface.co/spaces/huggingface/moe-blogpost · https://huggingface.co/spaces/huggingface/moe-gallery | free/open; no LICENSE file in Space | ~800k GPU hours of experiments; recipes use 8-GPU nodes (H100 80 GB, AWS P5 + EFA) | Published Nov 5 2026; note [2026-11-07](2026-11-07-steady-alex-bookmarks.md) |
| 2 | @cactuscompute, Nov 6 | Mirage: 22 MB visual-language model (7.8M encoder + 40.8M decoder, 2-bit); scene description, detection, OCR, segmentation, spatial relations in one pass; 74 ms on Galaxy S26 NPU / 107 ms CPU | https://x.com/cactuscompute/status/2118761482343313844 · https://cactuscompute.com/blog/mirage · https://huggingface.co/Cactus-Compute/mirage · https://github.com/cactus-compute/cactus | Apache-2.0 | `mirage.cact` ~20.6 MB; phones/wearables | Blog Nov 6 2026; note [2026-11-06](2026-11-06-steady-alex-bookmarks.md) |
| 3 | @Ldataengineer, Nov 2 | NVIDIA Auto Ontology: open-source semantic/ontology context layer between agents and databases; MCP server with 9 read-only tools; Databricks, Postgres, Snowflake, DuckDB | https://x.com/Ldataengineer/status/2117418155647684676 · https://github.com/NVIDIA/auto-ontology | Apache-2.0 | Docker Compose or Helm; defaults to Nemotron, any OpenAI-compatible endpoint | Repo created Apr 27 2026; note [2026-11-03](2026-11-03-steady-alex-bookmarks.md) |
| 4 | @0x0SojalSec, Nov 2 | Weight-space programming (csinva): Claude hand-set transformer weights; 959 programs, 10 algorithmic tasks at 100% within three attempts | https://x.com/0x0SojalSec/status/2117424378807976074 · https://csinva.io/weight-space-programming-autoresearch/analyze/toy_examples/report.html · https://github.com/csinva/weight-space-programming-autoresearch | none declared | small GPT-style transformer | Report Nov 2 2026; note 2026-11-03 |
| 5 | @NFT_Chen, Nov 2 | dsh-jailbreak-workflow / dsh-workflows (Minglink): workflow plugin for DeepSeek Harness 0.2.x; 15-step jailbreak-prompt research pipeline | https://x.com/NFT_Chen/status/2117486881399284175 · https://github.com/Minglink/dsh-jailbreak-workflow · https://github.com/Minglink/dsh-workflows | MIT | Node 22+ | Repos created Nov 1 2026; note 2026-11-03 |
| 6 | @TeksEdge, Nov 1 | Pithos: C inference engine for Liquid AI LFM models; reported LFM2.5-24B-A2B Q4_K_M 17.5–21.9 tps vs llama.cpp CUDA 11.2–11.3 on i5-10500H, 16 GB RAM, GTX 1650 Max-Q 4 GB | https://x.com/TeksEdge/status/2117081763944026592 | see note 2026-11-03 | 4 GB VRAM + 16 GB RAM test machine (developer-reported) | note 2026-11-03 |
| 7 | @OrcaRouter, Oct 31 | Mistral Large 4 (1T, 52B active) GGUF quant; 91.6% top-1 agreement; runs on 256 GB RAM | https://x.com/OrcaRouter/status/2116755292092604794 · https://huggingface.co/orcarouter/Mistral-Large-4-1T-A52B-GGUF | see [2026-11-02](2026-11-02-steady-alex-bookmarks.md) | 256 GB RAM | note 2026-11-02 |
| 8 | @jayden_teoh_, Oct 30 | Soft Multi-Token Prediction: one-line change `h_ntp += h_mtp.detach() - h_mtp` recovering KL self-distillation gradient to NTP | https://x.com/jayden_teoh_/status/2116228700467302551 (paper, code, HF linked in post) | see [2026-11-01](2026-11-01-steady-alex-bookmarks.md) | n/a | Oct 30 2026; note 2026-11-01 |
| 9 | @AndroidDev, Oct 29 | Android AppFunctions API ("Android MCP") officially in beta; apps expose functions as tools to agents (EXECUTE_APP_FUNCTIONS permission) | https://x.com/AndroidDev/status/2115937049630916872 · https://developer.android.com/ai/appfunctions | platform API; no license stated | Android | Announced at Android Dev Summit Oct 29 2026; note [2026-10-31](2026-10-31-steady-alex-bookmarks.md) |
| 10 | @ViC305, Oct 29 | Muse-Spark-Open-816B-A42B EXL3 SAGE 1.13 bpw quant; 96.48% top-1 agreement vs BF16 | https://x.com/ViC305/status/2115841052120956984 · https://huggingface.co/vcruz305/Muse-Spark-Open-816B-A42B-EXL3-SAGE-1.13bpw | Muse Model License (HF `other`) | 111.81 GiB, 15 shards; single 128 GB unified-memory system (DGX Spark) | HF created Oct 23 2026; note [2026-10-30](2026-10-30-steady-alex-bookmarks.md) |
| 11 | @vllm_project, Oct 27 | Spark-X2.6-1.7B (SparkLLM): on-device agent model, 1M native context, thinking none/low/high; day-0 vLLM incl. vLLM-Ascend | https://x.com/vllm_project/status/2115233234732917055 · https://huggingface.co/XHToken/Spark-X2.6-1.7B | Apache-2.0 | 1.71B params / 3.4 GB; GGUF, FP8, INT8, INT4 variants | HF repos Oct 18 2026; note [2026-10-29](2026-10-29-steady-alex-bookmarks.md) |
| 12 | @jerryjliu0, Oct 28 | Document Parsing Protocol (LlamaIndex): 140-rule draft standard for document parsing, usable as LLM eval rubric | https://x.com/jerryjliu0/status/2115516581925315034 · https://www.parseprotocol.com · https://www.llamaindex.ai/blog/introducing-the-document-parsing-protocol | see note 2026-10-29 | n/a | Oct 28 2026 |
| 13 | @wvo, Oct 23 | Goose programming language: no heap/GC/lifetimes, compiler-managed data stacks, compiles to C, bundled TinyCC | https://x.com/wvo/status/2113694480650166428 · https://github.com/aardappel/goose | Apache-2.0 | n/a | Releases v2026.1–v2026.3 (Oct 14–21 2026); note [2026-10-24](2026-10-24-steady-alex-bookmarks.md) |
| 14 | @RagavanThurair, Oct 23 | Dessa: Block's full-duplex speech-to-speech model trained entirely on speech; runs on consumer GPUs | https://x.com/RagavanThurair/status/2113671324400861645 | see note 2026-10-24 | consumer GPUs | Oct 23 2026 |
| 15 | @deepseek_ai, Oct 20 | DeepInfer: DeepSeek's production inference framework, open source; serves DeepSeek-V4.1-Flash (FlashMLA, DeepGEMM, DeepEP, DSpark drafting) | https://x.com/deepseek_ai/status/2112476496283775135 · repo in note [2026-10-21](2026-10-21-steady-alex-bookmarks.md) | Apache-2.0 | NVIDIA GPUs | Repo created Oct 16 2026; ~17.0k stars at pull |
| 16 | @jeff_shen_, Oct 19 | FlashMap: speculative decoding with flow maps; >6x faster on Qwen3-8B, lossless | https://x.com/jeff_shen_/status/2112379880390131738 · https://jshen.net/flashmap · https://arxiv.org/abs/2610.24365 | code MIT; HF drafters Apache-2.0 | n/a | arXiv Oct 16 2026; note 2026-10-21 |
| 17 | @aitrackerbot, Oct 16 | deepseek-v4.1-flash-1017 briefly in DeepSeek API list; since officially released | https://x.com/aitrackerbot/status/2111295736411300047 | MIT | see note [2026-10-18](2026-10-18-steady-alex-bookmarks.md) | DeepSeek release dated Oct 17 2026 |
| 18 | @OpenRouter, Oct 14 | Jev 1.14 (TypeSafe) on OpenRouter: structured-decision model, 262K context, $0.042/M input, output free | https://x.com/OpenRouter/status/2110525059093987468 | see note [2026-10-15](2026-10-15-steady-alex-bookmarks.md) | hosted | Oct 14 2026 |
| 19 | @bertgodel, Oct 14 | Ultramarine 1 Flash (Paper Instruments): post-trained from GLM-5.3 Flash; API at launch, weights announced for ~2 weeks later. HF repo `paperinstruments/Ultramarine-1-Flash` exists, created Oct 22 2026 (tags: fp8, license `other`) | https://x.com/bertgodel/status/2110400987622265232 · https://huggingface.co/paperinstruments/Ultramarine-1-Flash | HF `other` | see note 2026-10-15 | Oct 14 2026 announce |
| 20 | @Brjen, Oct 10 | Video comparison of Qwen 3.8 Flash Next IQ3_S vs IQ3_XXS vs Qwen 3.8 27B UD-Q4_K_XL; no new weights | https://x.com/Brjen/status/2109105176460071314 | n/a | local quants | note [2026-10-12](2026-10-12-steady-alex-bookmarks.md) |

Folder contents on this pull: 20 posts, all already filed in earlier scans. Other folders on the account: Moodils, Cool tech to try, tech updates, Memes, Cyber.

### 2. microsoft/BitNet

Baseline note: [2026-10-11-bitnet-watch.md](2026-10-11-bitnet-watch.md). No later BitNet delta notes exist in iris/.

- Checked 2026-11-10 ~10:20am CT. GitHub releases: none. Tags: none. License MIT. ~41.5k stars.
- `main` tip unchanged: `0b341e582aba…` ("Add VibeASR.cpp release to News (#596)", 2026-07-27T05:52:05Z). Last push 2026-07-27. No commits since the baseline.
- Official microsoft Hub repos (author=microsoft, search=bitnet): same six as the baseline — bitnet-b1.58-2B-4T, -bf16, -gguf, bitnet-embedding-0.6b, bitnet-embedding-270m, VibeVoice-ASR-BitNet. lastModified values unchanged from the baseline.
- Change since baseline: none.

### 3. Graphistry / Louie.ai (origin https://www.graphistry.com/blog/ai-coding-agents-investigation-harnesses)

Baseline note: [2026-10-07-graphistry-investigation-harnesses.md](2026-10-07-graphistry-investigation-harnesses.md); latest delta [2026-11-02-graphistry-delta.md](2026-11-02-graphistry-delta.md). Checked 2026-11-10 ~10:20am CT, covering Nov 2 onward.

- Graphistry blog: newest post still the Oct 9 2026 GFQL indexes post; the Oct 7 harness post is second. No post since. RSS https://www.graphistry.com/feed returned a captcha challenge on this check (no feed body read).
- Louie.ai: https://louie.ai/ and https://louie.ai/trainings return 200; https://louie.ai/blog returns 404. No new pages found.
- X, @lmeyerov (Nov 2–9): Nov 5 post on GFQL pipeline speedups vs Neo4j+GDS (2M edges: 12 s Neo4j+GDS, 2 s old GFQL, 0.2 s latest; 30M edges: 6 min, 7 s, 2 s; open source, `pip install graphistry`, CPU or GPU) https://x.com/lmeyerov/status/2118388854973730838 with docs page https://pygraphistry.readthedocs.io/en/latest/gfql/benchmark_filter_pagerank.html (https://x.com/lmeyerov/status/2118423367938380222). Nov 8 post quoting an IR-with-AI anecdote ("hour to minute"), "This why we do what we do in @LOUIE_AI" https://x.com/lmeyerov/status/2119519443462267318. Nov 9 reply on public-repo lockdown and contributor-PR prompt injection against coding agents https://x.com/lmeyerov/status/2119865996899147837. No @graphistry or @louie_ai posts in the search results for Oct 30–Nov 10.
- GitHub graphistry/pygraphistry: no release since 0.61.2 (Oct 24 2026); PyPI `graphistry` 0.61.2. Commits to `master` Nov 8–10 are hypergraph EventID handling (#2281 merged 2026-11-10 00:31 CT) and plotter extra-argument deprecation (#2279); none on skills/agents.
- louie-py: latest v0.9.0 (2026-07-26), PyPI `louieai` 0.9.0, no commits since Oct 30. graphistry-skills: latest v0.5.2, no commits since Oct 30. graphistry-mcp: tags v0.1.4/v0.1.1, no commits since Oct 30. Newest org repo: bsides-augusta-2026 (created Oct 20, last push Oct 23).

## Entry 2026-11-17 (weekly sweep, ~10:25am CT)

### 1. X bookmarks, folder "Keep an eye on this"
- Folder API read 2026-11-17 returned 20 posts (ids only, no pagination token). 12 are baseline items (#1–#12 above); 8 are new since 2026-11-10, all already filed in dated bookmark scans:
  - @henrikklee, Nov 15: Omarchy iPad installer teaser; project Omarchy A https://github.com/OrchardLinux/omarchy-a (v0.3.1 Nov 15 2026) · https://x.com/henrikklee/status/2122061805719851207 · note [2026-11-16](2026-11-16-steady-alex-bookmarks.md)
  - @TeksEdge, Nov 14: Nace.AI Weight-Space Quantization Qwen GGUFs (4.7–93.4 GB) https://huggingface.co/nace-ai · https://x.com/TeksEdge/status/2121724857343705176 · note [2026-11-15](2026-11-15-steady-alex-bookmarks.md)
  - @migtissera, Nov 13: Tess-4.5-594B-A17B (Inkling 2 Small post-train), Apache-2.0, ~394 GB https://huggingface.co/migtissera/Tess-4.5-594B-A17B · https://x.com/migtissera/status/2121348529910321660 · note 2026-11-15
  - @PeasantSmith, Nov 13: Maya v1.1.62 mixed AMD APU + NVIDIA GPU inference https://github.com/mw00/project-maya/releases/tag/v1.1.62 · https://x.com/PeasantSmith/status/2121371735157264831 · note 2026-11-14
  - @willdepue, Nov 12: checkpoint-forensics claim (initial-weight pattern to GPU type/seed) https://x.com/willdepue/status/2120992457630326841 · note [2026-11-14](2026-11-14-steady-alex-bookmarks.md)
  - @TeksEdge, Nov 12: Huawei MACaQ quantization toolkit, Apache-2.0 https://github.com/huawei-csl/MACaQ · https://x.com/TeksEdge/status/2120932135724884318 · note 2026-11-12
  - @Anbeeld, Nov 10: BeeLlama.cpp preview-v0.5.0 with SINQ quantization, MIT https://github.com/Anbeeld/beellama.cpp/releases/tag/preview-v0.5.0 · https://x.com/i/status/2120223380896972860 · note 2026-11-12
  - @Deepusleepy, Oct 26: T3 Tots launch post (Grok Bot companion for T3 Code) https://github.com/Deepusleepy/t3-tots · https://x.com/Deepusleepy/status/2114928745647895003 · note 2026-11-15
- Baseline items #13–#20 (Oct 10–23 posts) were not returned in the 2026-11-17 folder read; the read returned 20 posts total.

### 2. microsoft/BitNet
- Checked 2026-11-17 ~10:25am CT. Releases: none. Tags: none. `main` tip unchanged: `0b341e582afb` ("Add VibeASR.cpp release to News (#596)", 2026-07-27). Same six official microsoft Hub BitNet repos (newest created 2026-07-24, VibeVoice-ASR-BitNet). Change since 2026-11-10: none.

### 3. Graphistry / Louie.ai
- pygraphistry releases since 2026-11-10: 0.62.0 (2026-11-11 00:39 CT) https://github.com/graphistry/pygraphistry/releases/tag/0.62.0 and 0.62.1 (2026-11-12 01:31 CT) https://github.com/graphistry/pygraphistry/releases/tag/0.62.1. 0.62.0: FutureWarning for extra args to `nodes()`/`edges()` (strict TypeError targeted May 2027), hypergraph EVENTID warning, GFQL query-correctness fixes across pandas, Polars, cuDF. 0.62.1: GFQL cross-alias filter fixes, structured error for unsupported remote-mode programs (issue #2304), default-engine cuDF resolution for cross-alias WHERE, hypergraph GPU timedelta no longer mutates caller input. Master commits continue through 2026-11-16 (GFQL docs: cheatsheet predicates, Let output #2306).
- graphistry-skills: latest release still v0.5.2 (2026-07-26). Commits Nov 4–12 on the graphistry-mcp skill: community-ranking recipes, ties and blank-safe ranking, community totals, one-row community answers, kind filter (PR #39 merged 2026-11-11 CT) https://github.com/graphistry/graphistry-skills/commits/main
- louie-py: v0.9.0 (2026-07-26), no commits since 2026-10-22. graphistry-mcp: no change (tags 0.1.4/0.1.1, last commit 2025-10-09). https://louie.ai/ returns 200. Graphistry blog and RSS: RSS returned a captcha challenge again; blog listing not re-verified beyond page fetch.
- X, @lmeyerov Nov 11–16 (no @graphistry or @louie_ai posts found): Nov 16 replies describing coding-agent workflow: "intern-style" semi-autonomous long-running projects (morning/evening human check-in, autonomous coder following a dynamic plan, cron reviewer/planner) https://x.com/lmeyerov/status/2122377399371526148; human-in-the-loop tuning of repo {plan,review}/SKILL.md with layered review https://x.com/lmeyerov/status/2122202940584927277 and https://x.com/lmeyerov/status/2122142696034934932 (product-design misalignment, replacing "taste" with customer field demands recorded by FDEs/SEs); wiki and Gsheet reverse-entity-lookup index idea https://x.com/lmeyerov/status/2122425548983169297.

## Entry 2026-11-24 (weekly sweep, ~10:30am CT)

### 1. X bookmarks, folder "Keep an eye on this"
- Folder read 2026-11-24 returned 20 posts. 3 are new since 2026-11-17, all already filed in dated bookmark scans:
  - 2124890020263727264 (Nov 23): SSD expert streaming for DeepSeek V4.1; no repo linked in the post (author not confirmed) https://x.com/i/status/2124890020263727264 · note [2026-11-23](2026-11-23-steady-alex-bookmarks.md)
  - @swarogan, Nov 21: StrataFlux paper https://arxiv.org/abs/2611.08363 · https://x.com/swarogan/status/2124102691194306800 · note [2026-11-21](2026-11-21-steady-alex-bookmarks.md)
  - @mylifcc, Nov 20: Intel D270 vs NVIDIA RTX PRO 6000 Blackwell benchmark post https://x.com/mylifcc/status/2123997582825595108 · note 2026-11-21

### 2. microsoft/BitNet
- Checked 2026-11-24 ~10:30am CT. Releases: none. Tags: none. ~42.5k stars. `main` tip unchanged: `0b341e582afb` ("Add VibeASR.cpp release to News (#596)", 2026-07-27). Same six official microsoft Hub BitNet repos (newest created 2026-07-24). Change since 2026-11-17: none.

### 3. Graphistry / Louie.ai
- pygraphistry: latest release still 0.62.1 (2026-11-12). `master` commits through 2026-11-22 include release prep for 0.62.2 (PR #2360 merged 2026-11-22 01:07 UTC) https://github.com/graphistry/pygraphistry/commits/master ; no 0.62.2 release published at check time.
- graphistry-skills: v0.5.2 (2026-07-26), last commit 2026-11-12 (unchanged). louie-py: v0.9.0 (2026-07-26), last commit 2026-10-22 (unchanged). graphistry-mcp: unchanged. Newest org repo by creation: zed-sample-data (created 2025-11-21, pushed 2026-11-23).
- Graphistry blog: no new post found; https://louie.ai/ returns 200. @graphistry and @louie_ai: no posts since Nov 16.
- X, @lmeyerov Nov 18–24: Nov 23 GFQL post ("embeddable open source graph query language for agents+analytics"; +3 OSS contributors that weekend; PRs to be released that week) https://x.com/lmeyerov/status/2124889688003760564 ; Nov 23 post on what it means for a database to be optimized for agents, from learnings with GFQL and @louie_ai ("compute tier is often all you need") https://x.com/lmeyerov/status/2124735752055771178 ; Nov 19 post sharing an AI-safety piece on LLM inference providers and zero data retention https://x.com/lmeyerov/status/2123458100770517284 ; Nov 18 post seeking collaborators on AI cybersecurity evals https://x.com/lmeyerov/status/2123190391113740503.

## Entry 2026-12-01 (weekly sweep, ~10:30am CT)

### 1. X bookmarks, folder "Keep an eye on this"
- Folder read 2026-12-01 returned 20 posts; newest id 2124890020263727264 (Nov 23). Change since 2026-11-24: none.

### 2. microsoft/BitNet
- Checked 2026-12-01 ~10:30am CT. Releases: none. Tags: none. ~42.6k stars, MIT. `main` tip unchanged: `0b341e582afb` ("Add VibeASR.cpp release to News (#596)", 2026-07-27). Change since 2026-11-24: none.

### 3. Graphistry / Louie.ai
- Graphistry blog, Nov 30 2026: "Open-Weight Cybersecurity Models Pass 50% on BotsBench" https://www.graphistry.com/blog/open-weight-cybersecurity-models-botsbench-50-percent . Five Western open-weight models scored above 50% on the BotsBench CyBT-CTF leaderboard (Splunk BOTS-based, 1–3 days of human investigation tasks; Graphistry runs botsbench.com, and Louie.ai is one of the harnesses benchmarked): Reflection Beam 1.0 68% (tied #7; 501B A23B), Nvidia Nemotron 3.5 Super VL 59% (tied #23; 120B A12B), Thinking Machines Inkling 2 Small 59% (tied #23) and Mini 58% (tied #31), Mistral 4 Large 54% (tied #42). Posts: https://x.com/Graphistry/status/2127798845367025942 (Dec 1) and https://x.com/Graphistry/status/2127545961941704973 (Nov 30). Related earlier roundup (Aug 7 2026): https://www.graphistry.com/blog/botsbench-ai-security-openweight-model-roundup-tldr . Graphistry HF quant: https://huggingface.co/graphistry/GLM-5.3-Flash-W4AFP8 (created 2026-09-11).
- pygraphistry: PyPI `graphistry` 0.62.2 published 2026-11-22 (changelog dated 2026-11-21: docs for branch flow and AI review-budget skills, GFQL Let/cheatsheet doc fixes, cuDF nullable `keys(n)` fix, Cypher empty property map label/type fixes). No GitHub release object for 0.62.2 (latest GitHub release 0.62.1); latest tag listing not showing it. Changelog https://github.com/graphistry/pygraphistry/blob/master/CHANGELOG.md ; commits through 2026-11-25 are docs only.
- X, Nov 28: @Graphistry and @lmeyerov post that @zepphicc is adding bigger-than-memory graph queries to GFQL OSS; CPU mode reported faster than Neo4j and DuckDB, GPU mode next https://x.com/Graphistry/status/2126730622609899575 · https://x.com/lmeyerov/status/2126760331708141711
- louie-py: v0.9.0 (2026-07-26), PyPI `louieai` 0.9.0, no commits since 2026-10-22. graphistry-skills: v0.5.2, last commit 2026-11-12. graphistry-mcp: unchanged. https://louie.ai/ returns 200. @LOUIE_AI: no posts in range.

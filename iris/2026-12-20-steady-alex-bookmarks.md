# Steady_Alex bookmarks, 2026-12-20

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## 3:46pm run (~3:46pm CT, 2026-12-20)

2 new bookmarks, 0 memes. tech updates 1, For Workbench 1.

### tech updates

**Strata 0.2.36 (Niko1221/Strata) for NemoChonk-Nano-95B-A7B**
- Post: https://x.com/coldniko/status/2134759326036173014 (id 2134759326036173014; @coldniko; posted Dec 20 2026 3:14pm CT). Post: new update for Mistral's NemoChonk, supported on Pascal, Volta, RTX 20–RTX 50, RDNA2, RDNA3, RDNA4, Intel B-series, Strix Halo, DGX Spark and Mac; links https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- What: release notes describe 0.2.36 as a speed, long-context and stability release for NemoChonk-Nano-95B-A7B across NVIDIA, AMD, Intel Arc, Apple Silicon and DGX Spark. Ships with App 0.2.36, Control 0.1.87 and `strata-nemochonk` 0.1.87. Other model engines (Qwen4, Flash-Next, Qwen3.6, Hy4-Flash, Inkling-2-Mini, Ling-3.2-Air) have zero code changes.
  - Engine: 4-tier dynamic expert engine (VRAM, CPU experts, RAM-to-VRAM promotion, pageable RAM overflow tier); DMTP-5 speculative drafting with full 512-expert MTP depth 1–6 on 22+ GiB cards and Fast Partial-MTP (Hot-64 MXFP4 + 2-bit proxy draft head, −1.11 GiB VRAM); faster 10K prefill stack; native S4_K / S3_K / MXFP4 trunk support alongside shipped S8_K packs.
  - Long context: live resize 128K → 256K → 512K → 1M via CUDA VMM elastic KV; 128K context on 8 GB cards (RTX 3070, RTX 4060); opt-in `--conversation-cache-mib` host-RAM conversation cache. 30 GB+ cards and unified-memory systems verified up to 1M (1,048,576) context; 12–24 GB cards up to 512K. DMTP-5 verified bit-exact against plain decoding.
  - Vision: `--vision-mode auto|cpu|gpu` (CPU on cards below 22 GiB, GPU 1.75 GiB on 24 GB+ and unified memory); fixed NemoChonk vision grid formatting; image prefix reuse. Apple Silicon Metal does not read pictures yet.
  - Platforms: DGX Spark (linux-aarch64, sm_121) up to 1M; Intel Arc Pro B70 SYCL on Windows and Linux; AMD HIP per-family packages including RDNA4 gfx1200/gfx1201; Apple Silicon Metal 4; Volta V100 FP16 tensor-core prefill + DMTP-5; Pascal P40 / GTX 10 DP4A prefill; Turing RTX 20.
  - Packs measured: S8_K Ultra 47.22 GiB and Compact 35.53 GiB, at 128K context, greedy, DMTP-5 where supported. DMTP-5 writing tok/s, Ultra: RTX PRO 6000 Blackwell 344.0, RTX 5090 326.5, RTX 4090 139.5, RTX 3090 119.7, Apple M5 Max 108.54, Radeon AI PRO R9700 101.8, Tesla V100 80.1, DGX Spark 45.5, Tesla P40 15.7. Compact: RTX 5090 367.8, RTX PRO 6000 353.1, RTX 4090 210.3, RTX 3090 146.6, R9700 118.5, V100 109.3 (125.1 GPU-only), M5 Max 96.22. At 1M context, Compact on RTX 5090 345.9 tok/s.
- Links: release https://github.com/Niko1221/Strata/releases/tag/v0.2.36 ; repo https://github.com/Niko1221/Strata ; releases https://github.com/Niko1221/Strata/releases ; base model https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- License: Strata MIT. NemoChonk-Nano-95B-A7B-Preview: Mistral 5 Ecosystem Open-Weight License.
- Downloads: 34 files, about 5.43 GB total; installers for Windows x64, Linux x86_64 AppImage, macOS arm64 dmg; strata-nemochonk 0.1.87 builds for Linux x86_64 (CUDA 12, CUDA 13) and linux-aarch64 CUDA 13, macOS Metal.
- Release: Niko1221/Strata v0.2.36 published Dec 20 2026 2:52pm CT, marked Latest. Previous: v0.2.35 Dec 19 2026 7:57am CT.

### For Workbench

**OpenHack 2.1 pentester blog post (OpenHack)**
- Post: https://x.com/anshnotes/status/2134419279210770457 (id 2134419279210770457; @anshnotes; posted Dec 19 2026 4:43pm CT). Post: "hadrian (@hadriansecurity) just open-sourced a local AI pentester that beat ARTEX + Strix on PentestBench"; OpenHack 2.1; 27.7–33.1% of 761 vulns vs 17–23%. Links https://openhack.com/blog/openhack-pentester-open-source
- Blog: "OpenHack now runs pentests, and it's open source", by Ananay Arora (Founder, OpenHack), December 18, 2026. OpenHack 2.1 adds pentesting of a running web app to the open-source app. Blog: a pentest maps the app's pages and API routes, tests them, has a separate agent try to reproduce each finding, and writes and runs a short proof script; confirmed findings include the request and response, the proof script and a suggested fix; source code can optionally guide testing. Pentests work with OpenAI, Morph or any OpenAI-compatible endpoint; Codex or Claude Code subscriptions work for source scans, not yet for pentests. Testing runs in Docker limited to in-scope hosts. Also in 2.1: proof scripts for confirmed source-scan findings (not run), scan cost estimates, full-page scan start.
- Hadrian: the post attributes the release to hadrian (@hadriansecurity). The X profile @hadriansecurity is named "Hadrian", bio "Digital security insights from a hacker's perspective", website https://hadrian.io/ . The blog post, the OpenHack about page and the benchmarks page do not mention Hadrian.
- PentestBench (blog and benchmarks page): OpenHack, ARTEX and Strix run against 17 PentestBench web apps with 761 known vulnerabilities, given only the app address, same AI model within each comparison. Share found, GPT-6-Sol: OpenHack 27.7% (211/761), ARTEX 17.3% (132/761), Strix 17.2% (131/761). Ergo: OpenHack 33.1% (252/761), ARTEX 22.7%, Strix 17.3%. A vulnerability counts only if the run showed it working; one AI judge scored all tools.
- Links: blog https://openhack.com/blog/openhack-pentester-open-source ; benchmarks https://openhack.com/benchmarks ; PentestBench https://pentestbench.com ; PentestBench repo https://github.com/openhackai/pentestbench (MIT) ; repo https://github.com/openhackai/OpenHack ; release v2.1.1 https://github.com/openhackai/OpenHack/releases/tag/v2.1.1
- License: AGPL-3.0 (blog and repo).
- Requirements: macOS or Linux; pentests need Docker, source scans do not.
- Release: OpenHack. Latest release v2.1.1, Dec 18 2026 5:43pm CT; 2,826 stars at check time.
- Prior filing: Dec 18 11:52pm run (PR #97) filed OpenHack v2.1.0/v2.1.1 from @openhack's post.

## 7:56pm run (~7:56pm CT, 2026-12-20)

1 new bookmark, 0 memes. Cool tech to try 1.

### Cool tech to try

**Qwen4-35B on the Galaxy Z Fold 8 Hexagon NPU with a custom pure-C engine (@redp314)**
- Post: https://x.com/redp314/status/2134637189506236817 (id 2134637189506236817; @redp314, Paolo Rosson; posted Dec 20 2026 7:09am CT). Post: ran the pi coding agent against the author's own custom engine on the Samsung Galaxy Z Fold 8 NPU; qwen4-35b, ~20 tok/s, airplane mode, in flight; the engine is pure C on the Hexagon (no llama.cpp, no QNN). Includes a video.
- Author replies in the thread:
  - "Is this open source?" → "Not yet! Still working on some fine tuning!" (https://x.com/redp314/status/2134659874189705226 , Dec 20 8:39am CT)
  - "are we getting a repo soon?" → "Still doing some optimization!" (https://x.com/redp314/status/2134657024529256917 , Dec 20 8:27am CT)
  - Quant: "It's a custom quant around 2.5bpw" (https://x.com/redp314/status/2134642981978464764 , Dec 20 7:32am CT)
  - On the 17.9GB n-gram table: "Trimmed and from flash. Holds pretty well!" (https://x.com/redp314/status/2134661718496432194 , Dec 20 8:46am CT)
  - Setup: "Pi in termux" (https://x.com/redp314/status/2134695058519830978 , Dec 20 10:58am CT)
  - Heat and battery: "It does get pretty toasty! Battery runs out much faster then normal" (https://x.com/redp314/status/2134656119037686007 , Dec 20 8:24am CT)
  - Code quality: "I think it's comparable with opus 4.5 or 6." (https://x.com/redp314/status/2134650029789090224 , Dec 20 7:59am CT)
- Engine: the post and replies give no engine name. No repo is linked in the post or thread. The author's website https://www.paolorosson.com links GitHub https://github.com/pangoleen ; that account's 14 public repos include no Hexagon or phone-engine repo at check time. Other public Hexagon NPU engines for Qwen4-35B-A3B exist from other authors, e.g. https://github.com/afsozer/hexagon-qwen4 (MIT, bare-metal C, Hexagon v79); none is linked by this post.
- pi: AI agent toolkit and coding agent CLI, https://github.com/earendil-works/pi , MIT.
- Model: Qwen4-35B-A3B, https://huggingface.co/Qwen/Qwen4-35B-A3B , Apache-2.0; HF safetensors total 56,823,261,843 parameters (113.65 GB BF16 files).
- Hardware: Samsung Galaxy Z Fold 8 with Qualcomm Hexagon NPU. No RAM or storage figures given by the author.
- Release: personal demo post by @redp314 (Paolo Rosson), Dec 20 2026. Engine not released at check time.

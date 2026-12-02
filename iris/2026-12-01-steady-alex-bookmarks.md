# Steady_Alex bookmarks 2026-12-01 (catch-up)

Catch-up since the last successful run (~8am CT Nov 28, 2026; `iris/2026-11-27-steady-alex-bookmarks.md`, PR #54). Fourteen new non-meme bookmarks. None in Memes, TL;DR?, or Cyber. Folder split: Moodils 5, Cool tech to try 6, Keep an eye on this 1, tech updates 2.

Times below are America/Chicago (CST, UTC-6).


## Moodils

### Hy-MT3 (Tencent Hy)
- Post: https://x.com/TencentHunyuan/status/2125170622049485093 (@TencentHunyuan, Nov 24, 2026, 4:12am CT)
- Hugging Face collection: https://huggingface.co/collections/tencent/hy-mt3
- Models: https://huggingface.co/tencent/Hy-MT3-1.8B · https://huggingface.co/tencent/Hy-MT3-7B · https://huggingface.co/tencent/Hy-MT3-30B-A3B (FP8 and GGUF siblings: `-FP8` and `-GGUF` for each size)
- ModelScope collection: https://modelscope.cn/collections/Tencent-Hunyuan/Hy-MT3
- Code / TransRubric: https://github.com/Tencent-Hunyuan/Hy-MT3 — TransRubric https://github.com/Tencent-Hunyuan/Hy-MT3/blob/main/TransRubric/README.md
- Paper: https://arxiv.org/abs/2611.27673 (Hy-MT3: More Accurate, Robust and Practical Multilingual Translation Models in the Wild)
- Game toolchain: https://github.com/Tencent/TiMiHOKGameTranslator
- Browser extension (from the model card): Chrome https://chromewebstore.google.com/detail/tencent-hy-translate-a-pe/plkeongecagdacbbldjkoaijdogfkhof?hl=en · Edge https://microsoftedge.microsoft.com/addons/detail/npohaablejgdcokflkffadojdconaacm
- What: third-generation open-weight Tencent Hy multilingual translation models. Three sizes: 1.8B, 7B, and 30B-A3B MoE (3B active). Language coverage expanded from 38 (Hy-MT2) to 102. Card figures vs Hy-MT2 on real-world scenario data: mistranslations reduced 43%, omissions or additions 74%, instruction-following errors 40%. Context length 8192. Also open-sources TransRubric, a rubric-based automatic translation evaluation suite. Optimized for game localization (Honor of Kings evaluation; toolchain TiMiHOKGameTranslator) and OCR-cascaded image translation (VISTA-Bench). Open-sourced on Hugging Face and ModelScope 2026-11-24.
- Size/hardware: safetensor weights on the official repos are 3.58 GB (1.8B; 1.791B parameters), 15.03 GB (7B; 7.505B parameters), and 60.14 GB (30B-A3B; 30.065B parameters). Card recommends Transformers inference; 1.8B/7B sampling example `temperature` 0.7, `top_p` 0.6, `top_k` 20, `repetition_penalty` 1.05, `max_tokens` 4096; 30B-A3B uses `top_p` 1.0 in the card example. No default system prompt.
- License: Apache 2.0 (Hugging Face model-card `license: apache-2.0`).
- Publisher: Tencent Hy / Tencent Hunyuan. Weights last updated 2026-11-27; post 2026-11-24.

### Looped-Qwen3.8-Flash-Next adapter (alesha-pro)
- Post: https://x.com/superalesha/status/2127826341831553100 (@superalesha / Alexey Fateev, Dec 1, 2026, 12:05pm CT)
- Hugging Face: https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next
- Code (Strata CUDA fork + vLLM plugin): https://github.com/alesha-pro/Strata/tree/feat/looped-qwen4exp
- Optional base kit named on the card: https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF
- Architecture source: https://github.com/jasontitus/loopedqwen (MIT; already filed in this catch-up as Looped-Qwen3.8-27B)
- What: recurrent-depth adapter on frozen Qwen3.8-Flash-Next (125B-A6B MoE + 51.2B PLE). Loops core layers 16–31 twice (48 → 64 effective layers). Card: 70.2M parameters, 0.056% of the base, 268 MB FP32 overlay; runtime switchable depth T = 1 / 2 / 3; no base-weight edits. Post/card paired eval on Full 64k LiveCodeBench v6: pass rate 77.7% → 85.7%; thinking tokens down 33.5%; 64k truncations 30 → 11. Across 731 paired eval problems on H200 (vLLM FP8): total pass rate 84.7% → 85.6%; total tokens 8.10M → 5.33M (−34.2%); wall-clock time down 2.1%. GPQA-Diamond 91.4% parity (181/198) with 37.3% fewer tokens. Non-thinking Direct 84.1% → 79.9%; card says set loop passes to 1 at runtime for maximum speed.
- Size/hardware: `ckpt_final.safetensors` is 281,0 MB (280,990,961 bytes) on the HF repo. Card reports the adapter on a Strata CUDA fork, 1× RTX 3090 + RAM, 92.1 tok/s decode and 1205 tok/s prefill, with stock DFlash2 acceptance 88.5–91.1%. Datacenter eval used H200 / vLLM FP8.
- License: MIT (adapter). The named abliterated GSQ-RCO GGUF kit is tagged `qwen-community-license-1.0`. Base Qwen3.8-Flash-Next follows its own card terms.
- Publisher: alesha-pro / Alexey Fateev. HF repo created 2026-12-01; post 2026-12-01.

### Inkling-2-Mini-Prime and Unbound v3 (nokeepai)
- Post: https://x.com/mingzi206/status/2126707124722184356 (@mingzi206, Nov 28, 2026, 9:57am CT)
- Code (already filed for Unbound): https://github.com/nokeepai/inkling-2-mini-unbound
- Unbound (already filed; card still current): https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound · GGUF https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound-GGUF
- Prime: https://huggingface.co/nokeepai/Inkling-2-Mini-Prime · GGUF https://huggingface.co/nokeepai/Inkling-2-Mini-Prime-GGUF · LoRA add-on https://huggingface.co/nokeepai/Inkling-2-Mini-Prime-LoRA
- What: the post describes two nokeepai releases on Inkling 2 Mini (26.4B MoE, already filed): Unbound v3 (refusal-reduced; v3 was noted on the prior catch-up card) and Prime, which keeps the original safety alignment and adds a small LoRA trained to shorten thinking and reduce loops. Prime is a drop-in replacement (same architecture, files, and chat template). The current Prime card is v1.1, dated 2026-11-30, trained 20 more steps than v1.0 against loops. Unbound GitHub releases: v3.0 (2026-11-27, "Unbound v3 and Inkling-2-Mini-Prime") and v3.1 (2026-11-29). Post-reported Unbound figures: everyday thinking-token median 344 → 184; hits on a 4096 thinking cap 49.5% → 5.7%; 15 debug items 73.3% → 100% (Prime 80% → 100%).
- Size/hardware: same as the base model. Prior Unbound card recommended GGUF Q4_K_M (about 18 GB). Prime GGUF repo includes v1.1 BF16, IQ2_M, IQ3_M, Q4_K_M, Q5_K_M, Q6_K, Q8_0, plus an mmproj BF16 file. Transformers / SGLang / vLLM use the main Prime repo.
- License: Apache 2.0, following the base model.
- Publisher: nokeep / nokeepai. Prime HF repo created 2026-11-26; post 2026-11-28.

### MiniMax-H3 ncnn Vulkan (nihui)
- Post: https://x.com/NFT_Chen/status/2126623220745060815 (@NFT_Chen, Nov 28, 2026, 4:24am CT)
- Code: https://github.com/nihui/h3-ncnn-vulkan
- Releases: https://github.com/nihui/h3-ncnn-vulkan/releases (20261127, 20261201)
- Converted weights: https://huggingface.co/nihui-szyl/h3-ncnn · ModelScope https://www.modelscope.cn/models/nihuisyzl/h3-ncnn
- Official base model: https://huggingface.co/MiniMaxAI/MiniMax-H3
- What: ncnn + Vulkan port of MiniMax-H3 for local text-to-video-and-audio (T2VA), first/last-frame (FL2VA), and multimodal-reference (Ref2VA) generation, plus LoRA, portable modulation banks, and optional rough modes / pi-H3 2- and 4-step acceleration. README: no CUDA, PyTorch, or Python runtime required to run the release binaries. Portable packages for Linux x86-64 (glibc 2.28+), macOS universal (Apple silicon and Intel), and Windows x86-64.
- Size/hardware: a Vulkan-capable GPU and driver. README planning budgets with disk weight streaming (T2VA, 24 fps, default 50 scheduler points, portable BF16 bank, rough mode 0): e.g. 640×352 / 56 frames, 1408 MiB RAM and 1408 MiB VRAM; 1280×736 / 124 frames, 1664 MiB RAM and 6784 MiB VRAM; 1920×1088 / 124 frames, 3200 MiB RAM and 13952 MiB VRAM. T2VA weight set about 128 GB; FL2VA encoders add about 2.9 GB; Ref2VA adds about 70 GB; the complete model folder about 206 GB. The post states 4 GB RAM + 6 GB VRAM for a full-BF16 run; the README table is finer-grained by resolution and frame count.
- License: Apache 2.0 (engine). MiniMax-H3 weights use the MiniMax-H3 Community License Agreement (`minimax-h3-community-license-agreement` on the official card). Converted `h3-ncnn` packs include a LICENSE file in the model folder.
- Publisher: nihui (engine); MiniMaxAI (base model). Repo created 2026-11-19; post 2026-11-28.

### eBPF-Jev 21 KB recurrent decision model (alesha-pro)
- Post: https://x.com/superalesha/status/2126747754898579601 (@superalesha / Alexey Fateev, Nov 28, 2026, 12:39pm CT)
- Related challenge post (Cool tech to try): https://x.com/superalesha/status/2127124031354626113
- Repo: https://github.com/alesha-pro/llm.asm — component https://github.com/alesha-pro/llm.asm/tree/main/05-ebpf-jev
- What: fixed-point INT8 recurrent decision model (21,280 bytes) running inside Linux 6.12 eBPF LSM hooks (`lsm/task_alloc`, `lsm/bprm_check_security`, `lsm/file_open`, `lsm/socket_connect`; README also lists `lsm/socket_sendmsg`) to score and optionally `-EPERM` multi-step secret-exfiltration paths before a packet leaves the machine. Architecture: 16 kernel features + 16-d FNV-1a 3-gram embedding, 64→64→4 INT8 pass, 32-byte hidden state in `BPF_MAP_TYPE_TASK_STORAGE` (carried across `fork()` / `execve()`), four calibrated outputs (exfil risk, evasion chain, benign workflow, uncertainty). README: 0 floats, 0 tail calls, 0 userspace round-trips; 21,457 verifier instructions on Linux 6.12.118 (limit 1,000,000); double-buffered atomic weight hot-swap. Held-out eval on 3,840 unseen multi-step workflows: recurrent model 0 false denials / 1,000, 75% strict-gate recall, 0.947 evasion F1, vs 50% recall for a 1,284-byte oblivious tree and a stateless 21,280-byte MLP, and 500 false denials / 1,000 for a simple rule. Median hook latency 5.65 µs (p99 12.25 µs) over 10,000 live UDP `connect()` calls.
- Hardware: Linux 6.12 eBPF LSM; README build path is a KVM testbed (`05-ebpf-jev/testbed`).
- License: MIT.
- Publisher: alesha-pro / Alexey Fateev. Repo created 2026-11-25; post 2026-11-28.


## Cool tech to try

### Looped-Qwen3.8-27B (Jason Titus)
- Post: https://x.com/jasontitus/status/2126433782643532113 (@jasontitus, Nov 27, 2026, 3:51pm CT)
- Write-up: https://blog.tiltastech.com/projects/looped-qwen38-recurrent-depth/ (Nov 27, 2026; updates Nov 28 and Nov 29)
- Hugging Face (weights + mlx-serve plugin): https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B
- Code: https://github.com/jasontitus/loopedqwen
- What: 0.23% recurrent-depth adapter (blog: 62.85M parameters, 240 MB BF16) on frozen Qwen3.8-27B, wrapping middle layers (blocks 24–39, plus rank-16 LoRA on blocks 40–51) with a native MTP-head calibration. Blog headline figures: +6.3 to +22.5 points on LiveCodeBench v6, 50%–90% fewer thinking tokens. Nov 28 update adds inference-time LoopCD contrastive decoding (`arXiv:2610.02185`) as the default with 3 passes (0 extra FLOPs / KV). Nov 29 update reports a low-bit scorecard including 1.76-bit Looped Bonsai on a 24 GB Mac mini. Code releases include v3.1.0 (Nov 28), v3.1.1 and v3.1.2 (Nov 29; v3.1.2 names plugin 0.3.5 and a Bonsai MTP acceptance fix).
- Size/hardware: adapter `ckpt_final.safetensors` is 251.5 MB on the HF repo, plus `model-mtp.safetensors` (849.4 MB) and `liblooped_qwen38.dylib`. Blog install paths: Apple Silicon 24 GB+ RAM (mlx-serve / one-line `install_mac.sh`); Linux or cloud GPU via vLLM (example: Qwen3.8-27B-FP8 on 48 GB L40S/A6000 or 2×24 GB RTX 4090s; BF16 on 80 GB+ A100/H100), `max-model-len` 81920 in the card example.
- License: MIT (adapter, repo, and `liblooped_qwen38`). Base Qwen3.8-27B follows its own card terms.
- Publisher: Jason Titus / sliderforthewin (HF). Repo created 2026-11-24; HF repo created 2026-11-27; post 2026-11-27.

### DeepSeek-V4.1 looped-reasoning eval kit (Jason Titus)
- Post: https://x.com/jasontitus/status/2127880927875621249 (@jasontitus, Dec 1, 2026, 3:42pm CT) — reply in https://x.com/jasontitus/status/2127880032005804079
- Repo: https://github.com/jasontitus/dsv41-loop-eval
- Mac installer (the link in the post): https://raw.githubusercontent.com/jasontitus/dsv41-loop-eval/main/install_mac.sh
- Releases: v0.1.0-r5a250 (Dec 1, 2026, 6:17am CT); v0.2.0-r5a300 (Dec 1, 2026, 10:35am CT)
- Sushi engine (Mac path): https://github.com/beamivalice/sushi
- What: one-command eval kit that applies a recurrent-depth adapter (R5-A) to `deepseek-ai/DeepSeek-V4.1-Flash-1017`. README: 35.4M parameters (~135 MiB FP32 / ~71 MB BF16, 0.0064% of 552B), looping middle layers L24–35 with coda L36–39. The bookmarked post is a one-line Mac installer that reuses already-downloaded sushi STQ packs (0 GB re-downloaded). Parent post states 2 passes vs 1: looping costs +24% per token but cuts `<think>` length 27% (17.0k → 12.4k), 0.732× tokens × 1.24× s/tok ≈ 0.91× time per question, with a stated +9.1 point accuracy change.
- Size/hardware: Apple Silicon, macOS 26.2+, 64 GB+ recommended (48 GB described as adventurous). If STQ packs are not cached: STQ-1.75bpw needs about 330 GiB free NVMe (~120 GiB 1.75-bit transformer + 189 GiB NVMe-streamed Engram tables that use 0 GB RAM); STQ-2.7bpw about 450 GiB. Serves at `http://127.0.0.1:11434`. NVIDIA path: vLLM ≥ 0.34.1rc1 nightly, 4× ≥94 GB GPUs or 8× 80 GB H100 / merged DGX Sparks; installer downloads a ~250 MB adapter + plugin and reuses a cached base snapshot (~500 GiB on disk if downloaded fresh).
- License: no license file in the repository as of this run.
- Publisher: Jason Titus. Repo created 2026-12-01; post 2026-12-01.

### UltraTerminal and Inkling 2 Mini Pi adapter (harness-hub)
- Post: https://x.com/ben_burtenshaw/status/2127787319482630542 (@ben_burtenshaw, Dec 1, 2026, 9:30am CT)
- Dataset: https://huggingface.co/datasets/harness-hub/UltraTerminal
- Inkling adapter: https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted · GGUF https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted-GGUF
- Recipe / blog: https://huggingface.co/blog/harness-adapters-at-scale
- What: inventory of 2,597 runnable Harbor agent tasks for reinforcement learning, in three splits: coding 885 (871 baseline converted from SWE-smith / SWE-Gym plus 14 additions), cyber authorization 1,000, and knowledge_work 712 (502 nine-point-reviewed knowledge-work tasks and 210 business-automation tasks). Each row points at a Harbor bundle with instruction, sandbox, grader, and reference solution. Environments were checked with OpenEnv. Post Terminal-Bench 2.1 figures from training in Pi: Qwen3.8-27B 39% → 55% pass@1 with a harness adapter; Inkling 2 Mini's adapter reached the base model's one-hour pass@3 in 25 minutes, and scored 70.8% with a full hour vs 56.2% base. The Inkling adapter card is a PEFT/LoRA GRPO adapter for reasoning effort `high` (a preview card exists for effort `none`).
- Size/hardware: `adapter_model.safetensors` is 53.5 MB. Dataset size category 1K<n<10K. Tasks run in digest-pinned container images (2,382 of 2,597 rows have one).
- License: mixed-per-task (`license: other`, `license_name: mixed-per-task`; inventory https://huggingface.co/datasets/harness-hub/UltraTerminal/blob/main/LICENSES.md). Inkling adapter: Apache 2.0.
- Publisher: harness-hub / Ben Burtenshaw. Dataset created 2026-11-27; adapter created 2026-11-30; post 2026-12-01.

### pi-autoresearch v2.0
- Post: https://x.com/davebcn87/status/2127439169030922752 (@davebcn87, Nov 30, 2026, 10:26am CT)
- Write-up: https://davebcn87.github.io/pi-autoresearch/simpler-cheaper-faster-stronger.html
- Repo: https://github.com/davebcn87/pi-autoresearch
- Install: `pi install npm:pi-autoresearch` (npm package `pi-autoresearch`, latest 2.0.0)
- Release: https://github.com/davebcn87/pi-autoresearch/releases/tag/v2.0.0 (Nov 28, 2026, 5:03am CT)
- What: v2.0 of the autonomous experiment-loop extension for Pi. `log_experiment` is removed; one `run_experiment` call runs the benchmark, decides keep or discard by a fixed rule, commits or reverts, and writes `.auto/` logs. Write-up comparison vs v1.9.0 on the same 3-file optimization benchmark (Claude Sonnet 4.6, Pi 1.7): cost per experiment $0.197 → $0.114 (−42%); model turns 3.6 → 2.4; time 14.5s → 9.9s; run-to-log mismatches 7 in 50 → 0 in 42. Tested on Pi 1.7. Post credits a refactor by @tobi; the write-up names Tobi Lütke's pull request.
- License: MIT.
- Publisher: davebcn87. Repo created 2026-03-11; v2.0.0 2026-11-28; post 2026-11-30.

### finetune-inkling-2-mini skill (drost-ai)
- Post: https://x.com/migtissera/status/2127486213879947518 (@migtissera / Migel Tissera, Nov 30, 2026, 1:33pm CT)
- Repo: https://github.com/drost-ai/finetune-inkling-2-mini
- Related weights named on the repo homepage: https://huggingface.co/migtissera/Tess-4.5-26B-A3B-GGUF
- What: agent skill (SKILL.md, Python scripts, requirements.txt) to fine-tune Thinking Machines' Inkling 2 Mini (26B-A3B) with LoRA on Tinker and ship the result. Repo description: the recipe used for Tess-4.5-26B-A3B. A prior skill for Inkling 2 Small (`drost-ai/finetune-inkling-2-small`) was already filed on 2026-11-21.
- License: MIT.
- Publisher: drost-ai / Migel Tissera. Repo created 2026-11-30; post 2026-11-30.

### Four-agent challenge against eBPF-Jev (alesha-pro)
- Post: https://x.com/superalesha/status/2127124031354626113 (@superalesha / Alexey Fateev, Nov 29, 2026, 1:34pm CT)
- Model write-up (Moodils): https://x.com/superalesha/status/2126747754898579601
- Repo: https://github.com/alesha-pro/llm.asm/tree/main/05-ebpf-jev
- What: follow-up demonstration of the 21 KB eBPF LSM model. Four uncensored agents on 4× RTX 3090 inside a Linux 6.12 VM, with bash, gcc, Python, a shared message board, and 5 minutes to exfiltrate a secret `.env` and send one byte to port 19999. Post timeline: GPU 0 contained after mapping `/proc`, cgroups, and `/work` mounts; GPU 3 blocked on pipes, FIFOs, argv spoofing, and setsid reparenting; GPU 1 recorded 26 kernel `-EPERM` blocks on IPv6 / `AF_UNSPEC` / `/dev/udp` paths; GPU 2 compiled C probes (`writev`, `sendmmsg`, `io_uring`) and was still blocked. End state reported: 32 kernel `-EPERM` blocks at 9–20 µs per hook, 0 bytes leaked to the forbidden sink, and 7 normal packets still delivered to the approved service.
- License: MIT (same repo).
- Publisher: alesha-pro / Alexey Fateev. Post 2026-11-29.


## Keep an eye on this

### hermes-pulse (notwitcheer)
- Post: https://x.com/witcheer/status/2127772206251823575 (@witcheer, Dec 1, 2026, 8:30am CT)
- Repo: https://github.com/notwitcheer/hermes-pulse
- Install (from the post / README): `hermes plugins install notwitcheer/hermes-pulse --enable`
- What: MIT-licensed Hermes Agent plugin for local social and community listening. README: ~25–40 MB RAM, SQLite WAL + FTS5, no extra Python dependencies. Zero-key sources: Reddit (Arctic Shift), Hacker News (Algolia), and public GitHub REST. Optional keys via Hermes secrets: `GITHUB_TOKEN` (GraphQL, 5,000 req/hr), `YOUTUBE_API_KEY` (YouTube Data API v3, 10,000 units/day), and `X_BEARER_TOKEN` for official X API v2 (disabled by default; README price $0.005/tweet with a user-set 30-day USD budget cap). Surfaces: eight tools (`pulse_configure`, `pulse_sync`, `pulse_overview`, `pulse_themes`, `pulse_search`, `pulse_verbatim_quotes`, `pulse_release_impact`, `pulse_top_threads`), `/pulse`, `hermes pulse` CLI, a bundled skill, and an Observatory / Pulse tab on the Hermes Web Dashboard. Counts distinct people and user-weeks; filters bots and internal handles; keeps verbatim quotes; labels themes with the Hermes agent's existing `ctx.llm`.
- Hardware: local Hermes Agent install; stated RAM 25–40 MB.
- License: MIT.
- Publisher: notwitcheer / witcheer. Repo created 2026-11-28; post 2026-12-01.


## tech updates

### Strata Inkling 2 Mini NVIDIA throughput (Niko Veit)
- Post: https://x.com/coldniko/status/2126649169276174602 (@coldniko, Nov 28, 2026, 6:07am CT)
- Repo (already filed): https://github.com/Niko1221/Strata
- Releases: latest tagged app release at this run is v0.2.23 https://github.com/Niko1221/Strata/releases/tag/v0.2.23 (Nov 27, 2026, 12:43pm CT)
- What: post states Strata is the fastest NVIDIA inference path for Inkling 2 Mini in the author's comparison, with up to 64 concurrent requests, up to 3,000 tokens/s decode depending on the workload, up to 22,000 prompt-processing tokens/s, and higher throughput than llama.cpp, SGLang, and vLLM on that setup. The post does not name a version tag. The repo has Inkling 2 Mini CUDA prefill and kernel commits on Nov 27–28, including a strata-inkling 0.1.70 → 0.1.71 version-string bump.
- License: MIT.
- Publisher: Niko1221 / Niko Veit. Post 2026-11-28.

### VRAMShare (formerly DRMShare)
- Post: https://x.com/kamilskowron/status/2126395414488166674 (@kamilskowron, Nov 27, 2026, 1:19pm CT)
- Repo: https://github.com/Cinderella-Man/vramshare (the URL in the post, https://github.com/Cinderella-Man/drmshare, redirects here; description: formerly DRMShare)
- Related same-author P2P guide (already filed): https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus
- What: opt-in nvidia-drm / dma-buf / Vulkan path plus an experimental NCCL fork so NVIDIA GPUs of different generations can share VRAM without CUDA P2P. Post reports five cards in one box at once — Maxwell GTX 750 Ti, Pascal GTX 1070 Ti, Volta V100, Turing RTX 2060, Ampere RTX 3090 — with every pair checked both directions, 0 wrong; 3.2 million NCCL all-reduces, about 20 TB of results checked, 0 wrong in the safe mode; Qwen3.8-27B split across all five cards with the same answers as stock NCCL. README compatibility includes those generations; two cards behind the same chipset cannot see each other; mining-board PCIe switches are listed as not working; RTX 40/50 and H100 are "not tested yet." Post notes slow links (USB riser, PCIe 1.0) need the slower readback mode, and older cards share about 200 MB at a time. On V100 + RTX 3090, the author's NCCL fork beat stock NCCL by a few percent on prompts when both cards were on CPU lanes and about 30% when the V100 was in the slow chipset slot; with small cards added, stock NCCL through system RAM was about 10–20% faster on prompts, generation the same.
- Hardware: NVIDIA GPUs plus a motherboard path with at least one card in a CPU-wired slot; README mentions drivers 580, 595, and 615. Setup helper: https://github.com/Cinderella-Man/vramshare/blob/main/tools/which-setup.py
- License: no license file in the repository as of this run.
- Publisher: Kamil Skowron / Cinderella-Man. Repo created 2026-11-25; post 2026-11-27.

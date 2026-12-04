# Steady_Alex bookmarks, 2026-12-03

Baseline: all 19-digit post ids in iris/ notes. Account @Steady_Alex (default X connector, id 2093905271701590017, confirmed via get_users_me). Folders: Cool tech to try, Moodils, Keep an eye on this, tech updates, TL;DR?, Memes, Cyber. Total bookmarks 199; 3 new this run (0 memes). No new folders this run; Cyber is not new (first seen in the Oct 5 2026 note).

All three new items are filed only in the "Cool tech to try" folder.

Times below are America/Chicago (CST, UTC-6).

## Run ~11:53am CT

### Cool tech to try

**Router Freedom / PPPoE credential extraction (Xetera)**
- Post: https://x.com/i/status/2128130707847589942 (@fishjar, Dec 2 2026, 8:14am CT) — relays a tutorial by developer Xetera about ISPs that refuse to share the PPPoE broadband username/password.
- Tutorial (t.co expanded): https://xetera.dev/article/finding-your-isp-routers-credentials (Xetera, published Mar 1 2026)
- Tool (cross-platform desktop, one-click extraction): https://github.com/Xetera/router-freedom (Go; created Mar 1 2026; single tagged release "latest" Mar 1 2026; ~162 stars). On Windows it requires npcap (https://npcap.com/#download), installed separately.
- What: high-level — a utility and write-up for recovering the PPPoE account/password an ISP-supplied router uses, so the owner can substitute their own router. The desktop tool runs on the interface the ISP router is connected to and handles the PPPoE exchange automatically. (Attack procedure, payloads, and step-by-step extraction details intentionally omitted.)
- License: no LICENSE file / SPDX license detected on the GitHub repo (the author describes the tool as free and open source; the repo does not declare a license).
- Size/hardware: a computer with a wired Ethernet interface connected to the ISP router; npcap on Windows. Go source, run with `go run .`.
- Release/source: tool repo and article both dated Mar 1 2026.

**nvidia-compass (NVIDIA) — Hermes plugin over NeMo Relay traces**
- Post: https://x.com/i/status/2128504877185683526 (@Yan_xbt, Dec 3 2026, 9:01am CT; mentions @NVIDIAAI). Photo: https://x.com/Yan_xbt/status/2128504877185683526/photo/1
- Hermes Marketplace (install/signup page): https://hermes-agent.nousresearch.com/marketplace/nvidia-compass
- Code: https://github.com/NVIDIA-NeMo/nemo-compass (Python; created Sep 11 2026; latest release v0.3.0, Dec 2 2026; ~33 stars)
- PyPI: https://pypi.org/project/nemo-compass/ (installed into the Hermes environment when the plugin is enabled; latest 0.3.0)
- NeMo Relay docs: https://hermes-agent.nousresearch.com/docs/integrations/nemo-relay
- What: a verified Hermes plugin (maintained by NVIDIA) that reads the NeMo Relay session traces built into Hermes and summarizes recurring issues — tools that keep failing, wasted tokens (e.g. prompt-cache misses after tool changes), user-sentiment complaints, grader failures, and places where behavior diverges from an ETHOS.md document. Research preview; findings are to be checked against their sources. Selected session contents go to the model the user configures (the Hermes main model/endpoint by default). Install: `hermes plugins install nvidia-compass`, `hermes compass setup`, add COMPASS_API_KEY; run `hermes compass run` / `hermes compass report`. Marketplace page states it works on Hermes stable v0.23.6 (requires Hermes 0.22.0+).
- License: Apache-2.0 (nemo-compass repo).
- Size/hardware: Python package; requires a tool-calling-capable model endpoint. Linux, macOS, Windows.
- Release/source: nemo-compass v0.3.0 published Dec 2 2026; repo first pushed Sep 2026.

**Open-Kritt / open·kritt (Kritt-ai) — AI vulnerability-research orchestration**
- Post: https://x.com/i/status/2128417092303217063 (@thisguyknowsai, Dec 3 2026, 3:12am CT). Photo: https://x.com/thisguyknowsai/status/2128417092303217063/photo/1
- Code (t.co expanded): https://github.com/Kritt-ai/open-kritt (JavaScript; created Jul 20 2026; latest release v1.4.1, Aug 16 2026; ~2,480 stars)
- Site / docs: https://kritt.ai · https://docs.kritt.ai · research paper/launch: https://kritt.ai/open-kritt-launch
- What: an open-source, self-hosted platform that orchestrates AI agents for security/vulnerability research. One agent maps reachable entry points; separate agents each trace a code path in its own isolated container (inspect code, install tools, compile, run tests, fuzz, build a PoC). Raw findings are validated, de-duplicated, ranked, and exportable as a ZIP bundle. Works with Codex, Claude Code, and model providers including OpenAI, Anthropic, DeepSeek, OpenRouter, and xAI. The post states a two-person team earned $250,000 from a single bounty and open-sourced the system behind it; the repo README cites >$1,500,000 in bug-bounty payouts under the "Blockian" researcher name and a first-place Firedancer V1 audit result.
- License: AGPL-3.0.
- Size/hardware: requires Git, Docker with Docker Compose, and Node.js 20+. Agents run as root inside disposable Docker job containers; the maintainers advise running on a dedicated Docker host/VM. Default ports bind to 127.0.0.1 with no application auth.
- Release/source: repo public since Jul 20 2026; latest tagged release v1.4.1 (Aug 16 2026).

## Late run (~11:53pm CT)

Two new bookmarks (0 memes). Filed in Cool tech to try (Zero-Cool-Mini) and Moodils (DR Tulu 2).

### Cool tech to try

**Zero-Cool-Mini (Blackfrost AI)**
- Post: https://x.com/i/status/2128608228909228147 (@Blackfrost_AI, Dec 3 2026, 3:52pm CT) — announces Zero-Cool-Mini, a specialist built on Inkling-2-Mini for authorized cybersecurity work. Link in the post: https://huggingface.co/Blackfrost-Research/Zero-Cool-Mini
- Hugging Face: https://huggingface.co/Blackfrost-Research/Zero-Cool-Mini (ungated; created Nov 30 2026; last updated Dec 1 2026). Base models: https://huggingface.co/Blackfrost-AI/Inkling-2-Mini-Derisked and https://huggingface.co/thinkingmachines/Inkling-2-Mini
- Site: https://blackfrostai.com/
- Benchmark receipts/harness (linked from the model card): https://github.com/Blackfrost-AI/Blackfrost-Benchmarks (public; created Dec 1 2026) and https://github.com/Blackfrost-AI/Blackfrost-Benchmarks/tree/main/models/ZERO-COOL-MINI
- What: a private-preview release-candidate checkpoint described as a weight-level surgical BF16 specialization of Inkling-2-Mini-Derisked (312 of 1,244 tensors modified; quantization unchanged from upstream). Tuned for authorized cybersecurity work (vulnerability research, secure coding, detection engineering including YARA and Sigma, red-team work under written ROE), plus coding and native `inkling2` tool use. Upstream chat template retained; 262,144-token context (validated at that window on 4× B300). The post and card report 10/10 on Cyber-10 (0 refusals, 0 loops) and 91.67% (11/12) on Secure-Code-12. Training recipe and corpus are not released. Operator release gates on this checkpoint are listed as not yet run.
- License: Hugging Face tag `other`. The card states the release is subject to the upstream thinkingmachines/Inkling-2-Mini terms; that upstream repo is licensed Apache-2.0 (https://www.apache.org/licenses/LICENSE-2.0).
- Size/hardware: ~17.6B total parameters / ~5.4B active per token (three-pass loop). Native NVFP4/MXFP8 MoE plus BF16 attention/loop/router. Main shard 19,526,019,168 bytes (~19.5 GB) plus MTP module 635,801,416 bytes (~635.8 MB), ~20.2 GB total. Validated serving: SGLang Cookbook recipe (`lmsysorg/sglang:inkling-2-mini`) on Blackwell B300/GB300, TP=4/EP=4 at 262K context, or single-GPU TP=1/EP=1 (~19.5 GB weights). Library: sglang.
- Release/source: HF repo created Nov 30 2026; announcement post Dec 3 2026.

### Moodils

**DR Tulu 2 / DR-Tulu2-4B (Ai2)**
- Post: https://x.com/i/status/2128324092218552679 (@TeksEdge, Dec 2 2026, 9:03pm CT; mentions @allen_ai). Photo: https://x.com/TeksEdge/status/2128324092218552679/photo/1
- Hugging Face: https://huggingface.co/allenai/DR-Tulu2-4B (ungated; created Nov 30 2026; last updated Dec 1 2026). Collection: https://huggingface.co/collections/allenai/dr-tulu2. Base: https://huggingface.co/Qwen/Qwen3.5-4B
- Code: https://github.com/allenai/dr-tulu2 (Apache-2.0; created Nov 22 2026, 8:22pm CT; ~72 stars)
- Official blog (Dec 1 2026): https://allenai.org/blog/dr-tulu2
- Paper: https://allenai.org/papers/dr-tulu2 · https://arxiv.org/abs/2612.02821
- Training datasets: https://huggingface.co/datasets/allenai/dr-tulu2-web · https://huggingface.co/datasets/allenai/dr-tulu2-science · https://huggingface.co/datasets/allenai/dr-tulu2-finance
- Community GGUF: https://huggingface.co/bartowski/allenai_DR-Tulu2-4B-GGUF (Apache-2.0; created Dec 1 2026, 2:25pm CT). Card lists Q4_K_M at 2.74 GB and Q8_0 at 4.48 GB.
- What: a fully open dense 4B deep-research agent. Reinforcement learning was applied directly to Qwen3.5-4B, with no SFT and no teacher-model distillation. Trained in simulated search environments (DR-Anything) sequentially on General Web (400 steps), Science (200), and Finance (100). At inference it uses search and web-terminal tools over multiple turns to produce a short answer or long-form report. Trained with a 128K-token context and up to 150 tool calls per rollout. Ai2 reports an average of 49.3 across 10 research benchmarks (Qwen3.5-4B 30.8; Qwen3.5-397B 50.2; Tongyi-DR with summarizer 39.6).
- License: Apache-2.0 (model and repo). The model card also points to Ai2's Responsible Use Guidelines: https://allenai.org/responsible-use
- Size/hardware: 4B parameters (HF safetensors parameter count 4,539,265,536). Official BF16 weights are two shards totaling 9,078,627,480 bytes (~9.08 GB / 9.1 GB as stated in the bookmarked post). Official card recommendation for one BF16 session at the paper's 128K context: one BF16-capable GPU with 24 GB VRAM, 32 GB system RAM, and 10 GB free disk for the model files. The bookmarked post states that Q4 can run on an 8GB RTX-5060.
- Release/source: official blog dated December 1 2026; HF model created Nov 30 2026; code repo created Nov 22 2026, 8:22pm CT.

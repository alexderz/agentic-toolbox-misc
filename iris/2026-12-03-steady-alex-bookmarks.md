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

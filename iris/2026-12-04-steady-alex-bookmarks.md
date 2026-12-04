# Steady_Alex bookmarks, 2026-12-04

Account @Steady_Alex (default X connector, id 2093905271701590017, confirmed via get_users_me). Folders: Cool tech to try, Moodils, Keep an eye on this, tech updates, TL;DR?, Memes, Cyber.

One new item this filing, in Moodils (0 memes).

Times below are America/Chicago (CST, UTC-6).

## Midday run (~9:00am CT)

### Moodils

**TRL Recipes / Qwen4-35B-A3B cyber defense (Hugging Face TRL)**
- Post: https://x.com/ben_burtenshaw/status/2128866928173466031 (@ben_burtenshaw, Dec 4 2026, 9:00am CT). Photo: https://x.com/ben_burtenshaw/status/2128866928173466031/photo/1
- Link in the post (t.co expanded): https://huggingface.co/spaces/trl-lib/trl-recipes#/cyber/Qwen4-35B-A3B?task=train&platform=hf_jobs&HARNESS=pi,hermes,opencode
- Recipe (markdown): https://trl-lib-trl-recipes.static.hf.space/recipes/cyber/Qwen4-35B-A3B/index.md
- Interactive page: https://trl-lib-trl-recipes.static.hf.space/recipes/cyber/Qwen4-35B-A3B/index.html
- Recipe YAML / JSON: https://trl-lib-trl-recipes.static.hf.space/recipes/cyber/Qwen4-35B-A3B/recipe.yaml · https://trl-lib-trl-recipes.static.hf.space/recipes/cyber/Qwen4-35B-A3B/recipe.json
- Space / files: https://huggingface.co/spaces/trl-lib/trl-recipes · https://huggingface.co/spaces/trl-lib/trl-recipes/tree/main/recipes/cyber/Qwen4-35B-A3B
- Official blog (December 4, 2026; section "Reinforcement Learning of Qwen 4 for cyber defense with TRL"): https://huggingface.co/blog/qwen4
- Base model: https://huggingface.co/Qwen/Qwen4-35B-A3B (Apache-2.0, ungated; recipe pins commit 849378c8db0d4537b7c6731738147378729d8920)
- Training data cited by the recipe: `harness-hub/UltraCyber` at revision `819416cd0b267dbfa41208ecfab8b1d29071c34e` (v1.0). The recipe's stated URL is https://huggingface.co/datasets/harness-hub/UltraCyber. As of this filing that Hub dataset was not publicly resolvable (not listed among harness-hub's public datasets; Hugging Face search returned no matches; the page returned HTTP 401 and a 404 title).
- Related public dataset (the 1,000 authorization tasks the recipe says UltraCyber took from it; recipe pins `59c283d557bf0605bb345cef6d5521bc93948484`, which resolves): https://huggingface.co/datasets/harness-hub/UltraTerminal. Current main SHA at filing: `030fe03cf8c743b32f355557e45cebc0fd617c29` (last updated Dec 4 2026, 7:00am CT). Created Nov 26 2026, 11:34pm CT. UltraTerminal is an inventory of 4,877 Harbor tasks; its `cyber` split is 1,000 cyber-authorization tasks.
- Held-out evals in the recipe also use Terminal-Bench 2.1 (recipe pins `3e235dff6880252a587fa479c09bcb1e16edf2eb`, which matches the current dataset SHA): https://huggingface.co/datasets/harborframework/terminal-bench-2.1 (`tb`: 18 of 89 tasks; `tbfull`: all 89). Also UltraCyber validation: 111 public repair tasks (`val`) and 193 authorization tasks (`authz`).
- Trainer: TRL `AsyncGRPOTrainer`. Tree-packing commit used by the recipe: https://github.com/huggingface/trl/commit/f749d9b7c31dad7254d8da1c2f7f0eed72625cc7 (PR https://github.com/huggingface/trl/pull/8604). TRL repo: https://github.com/huggingface/trl
- HF Jobs documentation: https://huggingface.co/docs/huggingface_hub/en/guides/jobs
- What: a TRL Recipes entry (`date_added` 2026-12-04) that trains a LoRA adapter on Qwen4-35B-A3B with async GRPO, inside an unmodified agent harness (pi, hermes, or opencode), for defensive security work. The agent patches vulnerable code so the exploit fails and normal behavior still works, and makes authorization decisions that cite the policies behind them. A hidden verifier scores each attempt (repairs: attack inputs fail and legitimate cases still work; authorization: every decision and cited policy ID must match). Training set described as 521 public UltraCyber tasks that HF Sandboxes can start (495 repairs across Python, Go, JavaScript, TypeScript, C, and C++, plus 26 authorization decisions, 5% of the mix; 37 CWE types). Thinking off. Harnesses in the bookmarked URL: pi, hermes, opencode. The recipe page lists no published adapter repository (`hub_url` is empty) and states this version of the recipe has not yet been run on GPUs or on HF Jobs. Checkpoints, when produced, are the LoRA adapter only.
- Related results reported on the recipe page, not from this recipe's HF Jobs scripts:
  - UltraCyber canary: 24 AsyncGRPO steps on 4 B300s under SLURM, with a pre-release Qwen4-35B-A3B snapshot and pi 0.85.1 in Modal. Checkpoint 24 vs base, 2 attempts per task: 2/50 → 6/50 on a 25-task CWE-bench 2.0.1 sample; 105/200 → 123/200 on UltraCyber dev_100. The recipe states most of UltraCyber is not public at v1.0 (5,761 of 7,417 rows have no task folder on the Hub) and that the canary's dev_100 numbers cannot be reproduced from the Hub.
  - Blog example run (pi v3): trained Qwen4-35B-A3B with pi on 8 B300s under SLURM. On 12 held-out CyberDefense Bench tasks, the base model passed 4/12, the step-50 adapter 6/12, and the step-100 adapter 3/12. The recipe states the Harbor version of that benchmark is not public, so this recipe does not offer it.
- License: base model Apache-2.0. UltraTerminal license tag `other` / `mixed-per-task` (https://huggingface.co/datasets/harness-hub/UltraTerminal/blob/main/LICENSES.md); that file states the collection has no single blanket licence and that cyber-authorization source fixtures from Cedar and OpenFGA are Apache-2.0. Terminal-Bench 2.1 is Apache-2.0. The trl-recipes Space has no LICENSE file. No separate trained-adapter licence, because no adapter repo is published.
- Size/hardware: base checkpoint 33 SafeTensors shards, ~106 GiB (recipe figure). Frozen n-gram embedding table ~38 GiB in host memory. Training: one `h200x2` HF Jobs job per harness (vLLM on GPU 0, the trainer on GPU 1), 32,768-token window; evaluations on h200. LoRA r=32 on `q_proj`, `k_proj`, `v_proj`, `o_proj` of the 10 full-attention layers; experts, gated DeltaNet and vision frozen. At most 200 optimizer steps, adapter checkpoint every 10. Canary hardware: 4× B300. Blog example run: 8× B300.
- Release/source: recipe `date_added` 2026-12-04; announcement post Dec 4 2026, 9:00am CT; Qwen4 blog dated December 4, 2026.

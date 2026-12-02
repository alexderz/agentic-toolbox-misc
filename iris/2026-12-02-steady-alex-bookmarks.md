# Steady_Alex bookmarks, 2026-12-02

Baseline: all 19-digit post ids in iris/ notes. Account @Steady_Alex (default X connector). Folders: Keep an eye on this, tech updates, Moodils, Cool tech to try, TL;DR?, Memes, Cyber. Total bookmarks 199; 4 new this run (0 memes).

## Run ~11:50am CT

### Moodils

**Looped Gemma 4 26B (AgentSparko / SeraphimSerapis)**
- Post: https://x.com/AgentSparko/status/2127841196752159140 (Dec 1 2026, 1:04pm CT)
- Hugging Face: https://huggingface.co/seraphimserapis/Looped-Gemma-4-26B-A4B-it (v0.1-pilot, MLX adapter, 54 MB, created Dec 1)
- Code: https://github.com/SeraphimSerapis/gemmaloop (Apache-2.0)
- Base: mlx-community/gemma-4-26B-A4B-it-OptiQ-4bit; adapter loops a six-layer macro-block up to 3 times; needs the gemmaloop runtime (not stock mlx-lm or transformers). Prior art: jasontitus/loopedqwen (MIT).
- License: Apache-2.0. Reported: 10/30 -> 23/30 on a 30-problem pilot slice, about half the thinking tokens, 1.6x faster per question, over 2x with speculative decoding; trained about 11 min on a MacBook.

**Inkling-2-Mini Hermes harness adapter (yb2698)**
- Post: https://x.com/yb2698/status/2128115932753273095 (Dec 2 2026, 7:15am CT)
- Hugging Face adapter: https://huggingface.co/harness-hub/Inkling-2-Mini-hermes-adapted (LoRA, ~110 MB, Apache-2.0, created Dec 2); collection https://huggingface.co/collections/harness-hub/hermes
- Also: GGUF merged Q8_0 + LoRA (linked from the author's thread); AtomicChat/Inkling-2-Mini-Hermes-Agent-LoRA exists on HF as a separate repo.
- Base model: https://huggingface.co/thinkingmachines/Inkling-2-Mini (Thinking Machines, Apache-2.0, 26.4B params / 3.4B active multimodal MoE looped transformer, 1M context, ~20 GB checkpoint, created Nov 17 2026).
- Reported: trained with TRL AsyncGRPO against Hermes Agent v0.22.6 at high reasoning effort; SWE-bench Pro hard-51 pass@3 72.0% -> 84.0%, output tokens -37%, tool calls -25%; Terminal-Bench 2.1 same accuracy with about 40% fewer output tokens. Serve with vLLM --enable-lora, --max-lora-rank 32.

### tech updates

**Inkling-2-Mini on one RTX 3090 (Morrowmake, TensorFold + FITQ)**
- Post: https://x.com/Morrowmake/status/2128133695169262076 (Dec 2 2026, 8:26am CT)
- Code: https://github.com/Morrowmake/Inkling-2-Mini-RTX-3090-TensorFold (Apache-2.0, created Dec 2)
- Hugging Face: https://huggingface.co/Morrowmake/Inkling-2-Mini-FITQ-2.89bpw-Morrowmake (~10.1 GB, Apache-2.0); drafter Morrowmake/Inkling-2-Mini-DFlash2-FITQ-6.00bpw-Morrowmake (~500 MB); higher-quality 4.70bpw quant: https://huggingface.co/Morrowmake/Inkling-2-Mini-FITQ-4.70bpw-Morrowmake
- Hardware: 1x 24 GB RTX 3090 (sm_86), Linux Docker + NVIDIA Container Toolkit, ~15 GB disk for image + ~11 GB checkpoints, 6 GiB RAM; TensorFold 1.3.7; up to 256K context.
- Reported: decode up to 526 tok/s, prefill up to 10,000 tok/s.

### Keep an eye on this

**V100 HBM2 memory temperature (kamilskowron)**
- Post: https://x.com/kamilskowron/status/2128104554482831400 (Dec 2 2026, 6:30am CT)
- No repo or model; a hardware observation. Core vs memory sensors: nvidia-smi --query-gpu=temperature.gpu,temperature.memory; limits via nvidia-smi -q -d TEMPERATURE.
- Reported: 27B Q8 llama.cpp on a PCIe V100 (blower fan 50%): core 69 C, memory 85 C (rated max) after 4.5 min; at 75% fan memory ~75 C with memory clock 1053 MHz (~15% faster generation, no ECC errors); 100% only 2 C cooler. Memory clock tool credited: v100-unlock (FBR-ROM, arikamidotnet; FBR-RAM-Downloader on GitHub).


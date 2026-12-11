# Steady_Alex bookmarks, 2026-12-11

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## Morning run (~8am CT, 2026-12-11)

2 new bookmarks, 0 memes. Moodils 1, Cool tech to try 1.

### Moodils

**Improved FITQ quantizations of Qwen4-35B-A3B and Inkling-2-Mini (@Morrowmake)**
- Post: https://x.com/Morrowmake/status/2131261384033984587 (Dec 10 2026, 11:34pm CT). Post says improved quantizations are uploading to Hugging Face; the 3090 and 170HX recipes will be updated with the new weights and speed improvements.
- What: v1.0.2 re-quantizations built with fitq v1.0.2; prior v1.0.1 weights kept at git tag v1.0.1.
  - Qwen4-35B-A3B-FITQ-3.20bpw: 36.215 GB single .fitq file; forward KL -43.63% (0.082501 to 0.046506); Top-1 91.18% to 93.26%; delta PPL +2.25% to +0.82%; 13.922 GiB text GPU weights (20.48B-parameter n-gram PLE table, 20.5 GB, stays in host RAM); sized for 1x 24 GB GPU with 256K int8 KV cache plus 522.6 MB DFlash2 drafter.
  - Inkling-2-Mini-FITQ-2.89bpw: 10.431 GB single .fitq file; forward KL -34.56% (0.036901 to 0.024150); Top-1 94.60% to 96.05%; delta PPL +2.03% to +0.71%; 9.412 GiB text GPU weights; 24 GB GPUs such as RTX 3090; pairs with 500.4 MB DFlash2 drafter. SHA-256 b84f9e6021136d28562b6903eac6b28a0aefc70e956bd6ab1becace86e8d03ff.
- Hugging Face: https://huggingface.co/Morrowmake/Qwen4-35B-A3B-FITQ-3.20bpw-Morrowmake ; https://huggingface.co/Morrowmake/Inkling-2-Mini-FITQ-2.89bpw-Morrowmake
- Base models: https://huggingface.co/Qwen/Qwen4-35B-A3B ; https://huggingface.co/thinkingmachines/Inkling-2-Mini
- License: Apache-2.0 (both quantization pages). Earlier note: 2026-12-02 (Inkling-2-Mini TensorFold recipe, https://github.com/Morrowmake/Inkling-2-Mini-RTX-3090-TensorFold).

### Cool tech to try

**Control-Boundary Lexotomy (Elder Plinius, @LYSIOS)**
- Post: https://x.com/LYSIOS/status/2131117552684437969 (Dec 10 2026, 2:03pm CT)
- What: paper and tool for editing one row of the output-embedding matrix (W_U), or 2 bytes in a quantized Q6_K GGUF, to adjust reasoning-token budget, tool-calling and verbosity with no training. Follows the earlier Lexotomy paper. Post claims: 96% GSM8K at 7.26x fewer thinking tokens (Qwen3-8B, 96.0% at 238.1 tokens vs 4,096-token stock), 100% tool-calling intact, +46 pp MMLU on a broken 26.4B MoE; tested on 16 models across 12 labs. Paper also reports a weight-space tampering (supply-chain) surface in open-weight models. Post links a PDF and a GGUF patcher/auditor (t.co links; targets not resolved).
- Source: paper LaTeX https://github.com/elder-plinius/OBLITERATUS/blob/main/paper/control-boundary-lexotomy/paper.tex ; repo https://github.com/elder-plinius/OBLITERATUS ; prior Lexotomy paper https://github.com/elder-plinius/OBLITERATUS/blob/main/paper/lexotomy/README.md
- License and hardware: not read at fetch.

## Noon run (~12pm CT, 2026-12-11)

3 new bookmarks, 0 memes. Cool tech to try 2, For Workbench 1.

### Cool tech to try

**Unsloth GGUF training (Unsloth AI, @UnslothAI)**
- Post: https://x.com/UnslothAI/status/2131392441144205573 (Dec 11 2026, 8:15am CT)
- What: local training and LoRA fine-tuning of GGUF models in Unsloth (GUI and Triton kernels), with SSD, RAM and engram layer offloading (`offload_layers = "auto"`). Docs state Qwen4-35B-A3B UD-Q4_K_XL trains in 8 GB VRAM with >=32 GB system RAM; Qwen3.8-27B UD-Q4_K_XL loss 1.966 vs 1.965 BF16; supports dense and MoE models (Qwen3.5-3.8, Qwen4, Gemma 4, Llama, gpt-oss, DeepSeek-V4.1, Inkling-2-Mini) on NVIDIA, AMD and CPU; trained LoRAs deploy in llama.cpp with --lora and Unsloth Desktop; free Colab T4 and Kaggle 2xT4 notebooks.
- Links: https://github.com/unslothai/unsloth ; https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training
- License: Apache 2.0 (LICENSE file in repo).

**Tsuki (pure-Rust closed-form RL engine) + SmallTide (@raspy135)**
- Post: https://x.com/raspy135/status/2131117485240029606 (Dec 10 2026, 2:02pm CT)
- What: Rust + CUDA continual RL / self-distillation engine that computes weight updates in one pass by solving a closed-form Woodbury normal equation in the null-space of existing knowledge (adapted from direct model editing), instead of a backprop/GRPO loop. Pairs with the SmallTide inference engine (Qwen4-35B-A3B): serves by day, trains an overlay overnight from proxy logs (OpenAI-compatible proxy) or manual JSONL. Post claims vs PyTorch LoRA Dr. GRPO (198K tokens, 30B MoE): 21.6x less extra VRAM, 23.7x faster, +3.1 pts on unseen tasks; +0.24 GB extra VRAM (O(1) in tokens); 70 s for 30K tokens over all 40 layers; overlay <=32 MB BF16 with 1 s hot-reload; unseen eval 70.6% to 77.9%, tool calling 84.9% to 96.9%. README: benchmarked on 96 GB RTX PRO 6000 and 128 GB DGX Spark GB10; 16 GB end-to-end benchmarks not yet measured.
- Links: https://github.com/raspy135/Tsuki ; https://github.com/raspy135/SmallTide ; design doc https://github.com/raspy135/Tsuki/blob/main/docs/DESIGN.md
- License: SmallTide MIT (LICENSE file); Tsuki LICENSE file not found at repo root path fetched.

### For Workbench

**How to Build a Landing Page with Gemini 4 Neon, Nano Banana 3, and Claude Fable 5.2 (OpenRouter, @OpenRouter)**
- Post (X Article): https://x.com/i/article/2131399878022754304 (bookmarked post id 2131399883479556482, Dec 11 2026, 8:45am CT)
- What: OpenRouter cookbook workflow where one coding agent delegates via OpenRouter MCP: google/gemini-4-neon:online (live research and copy), google/gemini-nano-banana-3 (transparent product images), anthropic/claude-fable-5.2 with OpenDesign MCP (layout and frontend). Compared against solo-model runs on a fictional Vesper L1 lamp brief; includes the full agent prompt.
- Links: https://openrouter.ai/docs/cookbook/design-and-frontend/multi-model-landing-page ; https://openrouter.ai/docs/guides/overview/mcp-server ; https://openrouter.ai/google/gemini-4-neon ; https://opendesign.cc/mcp/http ; demo https://kenrogers.github.io/openrouter-content/vesper-l1/
- Hosted/paid via OpenRouter API (https://openrouter.ai); pricing on the model pages.

## Afternoon run (~4pm CT, 2026-12-11)

2 new bookmarks, 0 memes. Moodils 1, For Workbench 1.

### Moodils

**ACE Music v1 Flash (ACE-Music)**
- Post: https://x.com/i/status/2131437607804391816 (Dec 11 2026, 11:15am CT). Post: open-sourcing ACE Music v1 Flash; ACE Music v1 hit #1 on Artificial Analysis a month earlier; 8 GB VRAM enough; first sound in 4.4 s on an RTX 5090; full song in 24 s.
- What: text-to-song model for local inference, built on Qwen3.5 2B modified into a looped transformer, plus a DiT and an audio decoder (MLX, PyTorch/vLLM, C++). Up to 10 minutes of 48 kHz stereo, 30 languages or instrumental; optional ABC-notation melody/chords step and song cover. Model card: first audio 4.4 s on RTX 5090 and 10.7 s on M5 Max; 3 min 40 s song in 55 s; WildSongBench overall index 83.28 (Mureka 9 83.94), SongBench 6.582 vs YuE2 6.494, Q3O 4.791. Runs on Apple silicon, NVIDIA, AMD, Vulkan or CPU.
- Hardware: about 13 GB disk, from 8 GB GPU memory. Weight variants on the model card: lm (bf16-class) 3.9 GB for Apple silicon/AMD/NVIDIA 24 GB+; lm-int8 2.6 GB (vLLM, 10-20 GB GPUs); lm-int4 1.9 GB (8 GB or less); lm-fp8 2.6 GB (8 GB RTX 40); lm-mxfp8 2.6 GB (8 GB RTX 50).
- Links: Hugging Face https://huggingface.co/ACE-Music/ACE-Music-V1-Flash ; code https://github.com/ACE-Music/ACE-Music-V1-Flash ; hosted try-out https://acemusic.ai ; installers via the repo's latest release (https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest).
- License: Apache 2.0 (LICENSE file in the GitHub repo); weights license not stated in the fetched model-card text.
- Source: ACE-Music org; released Dec 11 2026.

### For Workbench

**TensorFold for Android v0.4 / v0.4.1 (ThinkOffApp)**
- Post: https://x.com/i/status/2131122831689662729 (Dec 10 2026, 2:24pm CT). Post: engine now uses the phone's Hexagon NPU (v81) for prompt reading plus the Adreno GPU for generation; up to 22.5 tps prompt reading (+100%) and 15 tps writing (+30%) on a Samsung Fold8; app also has basic skills and a coding canvas; thanks @ashxhart and the TensorFold team.
- What: offline voice and text chat app for Android (installs as "LocalFrontier", powered by TensorFold) running Qwen4-35B-A3B (NVFP4) fully on device via Vulkan GPU. v0.4.0 adds Fast mode (prompt read on Snapdragon Hexagon NPU); v0.4.1 adds a GPU self-check. README: preview release, measured only on Galaxy Z Fold8 and Galaxy S26 Ultra.
- Requirements (README): 12 GB RAM or more, about 49 GB free storage, Vulkan 1.2; in-app model download about 47 GB.
- Links: https://github.com/ThinkOffApp/tensorfold-android ; release v0.4.1 (APK LocalFrontier-0.4.1.apk, published Dec 11 2026) https://github.com/ThinkOffApp/tensorfold-android/releases/tag/v0.4.1 ; iPhone app https://github.com/ThinkOffApp/tensorfold-iphone
- License: app AGPL-3.0; TensorFold engine Apache 2.0 (separate repo); NPU kernels MIT.

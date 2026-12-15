# Steady_Alex bookmarks, 2026-12-14

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## 8pm run (~7:53pm CT, 2026-12-14)

1 new bookmark, 0 memes. Moodils 1. @Steady_Alex had 198 bookmarks at check time.

### Moodils

**Adaptive-Harmonic-Inkling-2-Mini (Rapid-MLX, @rapidmlx)**
- Post: https://x.com/rapidmlx/status/2132545767051231299 (id 2132545767051231299; posted Dec 14 2026 12:38pm CT)
- What: a 4.04 MB (2,068,994-parameter) harmonic sidecar adapter plus runtime plugins for Thinking Machines Lab's Inkling-2-Mini (26.4B total / 5.4B active looped MoE; 24 physical layers, middle core looped 3 times = 48 effective layer visits). Base weights are unchanged. The adapter lets test-time depth scale from 48 to 84 effective layer visits (middle core looped 3 or 6 times). Modes: phase_latch (default; stays at 48 layers, then latches to 84 for the rest of a thinking block once a convergence residual passes a threshold or thinking passes 2,048 tokens), adaptive (per-token 48 or 84), fixed_t6 (84 on every token), stock_t3 (bit-exact stock 48). A two-stage "Harmonic Cascade" runs stock depth first and reruns only prompts that hit the length limit at deeper depth. Model card figures, Harmonic Cascade vs stock Inkling-2-Mini (15.7 GB): AIME 2024 76.7% to 90.0%; AIME 2025 76.7% to 86.7% (93.3% at a 40,960-token cap, median thinking tokens -29.7%); LiveCodeBench v6 61.1% to 66.9%; GPQA-Diamond 76.3% to 79.3%; HumanEval+ 89.0% to 92.1%; BFCL v3 88.6% to 90.0%; IFEval 89.2% to 93.6%; 11-suite total 66.09% to 68.60% (N = 1,675).
- Links: Hugging Face, NVIDIA (SGLang / vLLM / Transformers plugins) https://huggingface.co/rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini ; Hugging Face, Apple Silicon 4-bit MLX https://huggingface.co/rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini-4bit-MLX ; base model https://huggingface.co/thinkingmachines/Inkling-2-Mini ; base 4-bit MLX https://huggingface.co/mlx-community/Inkling-2-Mini-4bit ; Rapid-MLX engine https://github.com/raullenchai/Rapid-MLX ; Rapid-MLX PR adding the alias https://github.com/raullenchai/Rapid-MLX/pull/6159 (merged Dec 11 2026) ; Rapid-MLX v1.1.8 release https://github.com/raullenchai/Rapid-MLX/releases/tag/v1.1.8
- License: Apache-2.0 for the sidecar adapter and runtime plugins (HF cards). Base weights: Apache-2.0 (thinkingmachines/Inkling-2-Mini). Rapid-MLX engine: Apache-2.0.
- Size/hardware: NVIDIA repo holds only the sidecar and plugins (adapter safetensors 4,138,972 bytes; repo ~6.3 MB) and reuses existing thinkingmachines/Inkling-2-Mini weights; install `pip install "git+https://huggingface.co/rapid-mlx/Adaptive-Harmonic-Inkling-2-Mini"`, enabled with INKLING2_HARMONIC_ENABLE=1. Apple Silicon repo bundles the 4-bit weights plus adapter, ~17.3 GB total. MLX card: requires 24 GB+ Apple Silicon unified memory (15.71-15.96 GiB active peak), runs on 16 GB Macs with `--ssd-offload`; card decode speeds 74.2 tok/s Orbit-1, 50.7-54.2 tok/s adaptive, 43.1 tok/s fixed_t6. The post says "just 16 GB RAM".
- Release: rapid-mlx on Hugging Face; NVIDIA repo created Dec 11 2026, both repos last modified Dec 14 2026 12:31pm CT. Rapid-MLX v1.1.8 (Dec 11 2026) lists adaptive-harmonic-inkling-2-mini-4bit as experimental, 24 GB minimum memory.

## Midnight run (~11:47pm CT, 2026-12-14)

1 new bookmark, 0 memes. Moodils 1. @Steady_Alex had 198 bookmarks at check time.

### Moodils

**Unsloth GGUFs for DeepSeek-V4.1-Flash-1214 (Unsloth, via @ItsmeAjayKV)**
- Post: https://x.com/ItsmeAjayKV/status/2132652573819883797 (id 2132652573819883797; posted Dec 14 2026 7:42pm CT). Quotes Unsloth's announcement: https://x.com/UnslothAI/status/2132648900880445531
- What: Unsloth Dynamic GGUF quantizations of DeepSeek's DeepSeek-V4.1-Flash-1214, an open-weight multimodal (image-text-to-text) MoE model. Unsloth docs: 552B backbone plus 196B Engram parameters, 1M-token context, for coding, computer use and reasoning. DeepSeek card, 1214 vs 1017: Terminal-Bench 4.1 61.1 vs 39.2; Terminal-Bench Science 0.1 46.5 vs 11.3; SWE-sweep 13.1 vs 4.9; OSWorld V2.1 83.3 vs 74.9; THU-ResearchMath 65.7 vs 42.7. DeepSeek says 1214 uses parallel tool calling to cut tool-call round trips with output length comparable to 1017. Unsloth announcement: 1-bit retains ~91.2% accuracy, size from 515 GB to 250 GB (-54%); runs on 64GB+ RAM setups. The bookmark post says UD-IQ1_S is 233 GB and retains 91% accuracy.
- Links: GGUF repo https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF ; base model https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 ; Unsloth run guide https://unsloth.ai/docs/models/deepseek-v4.1-flash ; Unsloth code https://github.com/unslothai/unsloth ; Unsloth Desktop https://unsloth.ai/docs/desktop ; DeepSeek prompt toolkit https://github.com/deepseek-ai/deepseek-recipe ; previous release https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017
- License: MIT (GGUF repo card and base model card/LICENSE).
- Size/hardware: GGUF folder totals (HF file listing): UD-IQ1_S 232.98 GB, UD-IQ1_M 250.40 GB, UD-IQ2_XXS 300.48 GB, UD-Q2_K_XL 334.79 GB, UD-IQ3_XXS 394.74 GB, UD-IQ3_S 423.63 GB, UD-Q3_K_XL 491.21 GB, UD-Q4_K_XL 506.85 GB, UD-Q8_K_XL 508.38 GB, Q8_0 514.52 GB, BF16 698.85 GB. Separate files: dspark draft Q8_0 7.98 GB and BF16 8.51 GB; mmproj BF16/F16 0.97 GB each; imatrix 0.79 GB; standalone Engram tables (IQ4_NL 110.60 GB up to BF16 393.23 GB). Unsloth recommended RAM + VRAM (or unified memory): 1-bit 64-80 GB; 2-bit 80-96 GB; 3-bit 128 GB; 4-bit 128-256 GB; 8-bit 128-256 GB. Docs: 64 GB RAM + VRAM plus 233 GB SSD space for UD-IQ1_S; the 110 GB Engram table streams from disk, and MoE LRU caching keeps only a cache resident; 2-bit: 80 GB for UD-IQ2_XXS, 86 GB for UD-Q2_K_XL. Card: Q8_0 loads in mainline llama.cpp; UD-Q8_K_XL uses MXFP8 and loads only in Unsloth.
- Release: Unsloth on Hugging Face; GGUF repo created Dec 14 2026 7:00am CT, last modified Dec 14 2026 8:03pm CT. Base model deepseek-ai/DeepSeek-V4.1-Flash-1214 by DeepSeek; HF repo created Dec 12 2026 9:40am CT, last modified Dec 14 2026 9:00am CT.

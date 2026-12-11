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

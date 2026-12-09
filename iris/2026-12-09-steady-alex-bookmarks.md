# Steady_Alex bookmarks, 2026-12-09

Account @Steady_Alex (default X connector, id 2093905271701590017). Folders: Keep an eye on this, For Workbench, Moodils, Cool tech to try, tech updates, TL;DR?, Memes, Cyber. Times are America/Chicago (CST, UTC-6).

## Noon run (~11:54am CT)

2 new bookmarks, 0 memes. Both in Moodils; both about Upstage Solar Mini 4.5.

### Moodils

**Upstage Solar Mini 4.5 (@upstageai)**
- Post: https://x.com/upstageai/status/2130463733902397943 (Dec 8 2026, 6:45pm CT)
- What: hosted compact mixture-of-experts agent model from Upstage (South Korea). 34B total parameters, 3B active per token. Official release version `solar-mini-4-5-261203`, release date 2026-12-03 (Upstage Console model history); preview `solar-mini-4-5-preview` (listed 35B / 3B active, 2026-11-23) deprecated the same day. Context 512K (hosted API accepts up to 524,288 input tokens); max output 128K tokens; training data cut-off Aug 2026; English, Korean, Japanese. Capabilities: chat, reasoning, structured outputs, tool calling; OpenAI SDK compatible.
- Architecture (Upstage technical blog): 40 layers in 10 blocks, each block three Solar Delta Attention (linear) layers and one Solar Sparse Attention (softmax) layer; every layer MoE. SSA groups preceding tokens into blocks of 128, selects up to 32 blocks, and adds one representative token out of every 4 from the rest of the sequence.
- Benchmarks (Upstage technical blog table): Artificial Analysis Intelligence Index v5.0.2 24.45 (Qwen4 35B-A3B 24.7); Terminal-Bench 2.1 82.4 (Qwen4 80.2); OfficeQA Pro 69.9 (Qwen4 40.6); AutomationBench 63.7 (Qwen4 57.9); HLE-Diamond 16.4 (Qwen4 11.1); SEC Bench Pro 39.6 (Qwen4 35.8); GDPval Elo 1561 (Qwen4 1490). Upstage: highest on 18 of 26 benchmarks in its comparison. Single B200, 32,768 input / 1,024 output tokens: 474 tokens/s.
- Hardware: Upstage says with FP8 weights it can run on a single NVIDIA A100 80GB GPU; on-premises deployment by contacting Upstage.
- Access: Upstage Console model name `solar-mini-4-5`; OpenRouter `upstage/solar-mini-4-5`. Standard API pricing $0.10 per million input tokens, $0.40 per million output tokens; 90% off on Upstage Console and OpenRouter through December 15 (UTC). Free in Hermes Agent through Nous Portal until January 6 (UTC) (model `upstage/solar-mini-4-5:free`).
- Official: https://upstage.ai/blog/en/solar-mini-4-5 (Introducing Solar Mini 4.5); technical blog https://upstage.ai/blog/en/solar-mini-4-5-tech-blog (Inside Solar Mini 4.5: Hybrid Attention for Efficient Long-Context Inference); model history https://console.upstage.ai/docs/models/history.md ; OpenRouter https://openrouter.ai/upstage/solar-mini-4-5
- Open weights: no Solar Mini 4.5 model-weights repo found on the Upstage Hugging Face org. Hugging Face has only the tokenizer: https://huggingface.co/upstage/solar-mini-4-5-tokenizer (vocabulary 196,608; license other, "upstage-solar-license"; created 2026-11-20).

**Solar Mini 4.5 technical report summary (@TeksEdge)**
- Post: https://x.com/TeksEdge/status/2130475014277509624 (Dec 8 2026, 7:30pm CT)
- What: summary of the Solar Mini 4.5 technical report. Post figures: 34B total / 3B active; 512K context (1M tested internally); 474 tps at 32K input on a B200; single A100 80GB with FP8; attention mix 75% Solar Delta Attention / 25% Solar Sparse Attention; FlashSDA kernel about 3x attention-kernel throughput vs the public Kimi Delta Attention kernel at 8K; 42% lower TTFT at 1M context in Upstage's sparse-attention comparison; FlashSDA released under MIT. Post's theoretical raw weight sizes: BF16 68 GB, FP8 34 GB, 4-bit 17 GB, 3-bit 12.75 GB. Post states no public model weights and no GGUFs yet.
- FlashSDA kernel repo: https://github.com/UpstageAI/FlashSDA (MIT; 5 stars at fetch; created 2026-12-07 5:26pm CT). README: GPU kernels for Solar Delta Attention, fused forward and backward kernels in TileLang, no decode kernel; runs only on NVIDIA GPUs with compute capability 10.0 (SM100), e.g. B200; tested CUDA 13.2, Python 3.10+, PyTorch 2.8+. On a B200, forward+backward on 12 sequences of 8k tokens about 3x faster than the KDA kernel of flash-linear-attention.
- Paper: https://arxiv.org/abs/2612.08728 "Solar Delta Attention: Channel-Grouped Decay Gates for Chunkwise Delta-Rule Linear Attention" (published 2026-12-05 3:39am CT).

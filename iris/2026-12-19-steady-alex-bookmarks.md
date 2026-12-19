# Steady_Alex bookmarks, 2026-12-19

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## 7:47am run (~7:47am CT, 2026-12-19)

1 new bookmark, 0 memes. Moodils 1.

### Moodils

**INTELLECT-4 (Prime Intellect)**
- Post: https://x.com/PrimeIntellect/status/2134141352564969675 (id 2134141352564969675; @PrimeIntellect; posted Dec 18 2026 10:18pm CT). The t.co link in the post is the attached video. Thread links: open weights https://huggingface.co/PrimeIntellect/INTELLECT-4 , OpenRouter https://openrouter.ai/prime-intellect/intellect-4 , blog https://www.primeintellect.ai/blog/intellect-4 , Prime Agent https://github.com/PrimeIntellect-ai/prime-agent
- What: INTELLECT-4 is a Mixture-of-Experts model with 284B total and 13B active parameters, post-trained from deepseek-ai/DeepSeek-V4-Flash-Base. It is trained natively as a recursive language model (RLM): it acts by writing Python in a persistent kernel, calls tools from code, compacts its own context to work past the context window, and delegates subtasks to sub-agents. Card: context length 1M tokens; text only; reasoning efforts low, high, max (default max); MXFP8 precision; no Jinja chat template, prompts rendered with the renderers library. Recommended harness: Prime Agent.
  - Training (blog and thread): full post-training on Model Factory (SFT, asynchronous RL, evaluation); all data made in-house with Data Factory (5.2M SFT sequences, about 21,400 RL tasks). RL ran 1,130 steps over 9.5 days on 456 NVIDIA B200s, over 5M rollouts. One run trained three reasoning efforts.
  - Card mean benchmark scores: overall 54.3%, coding 43.2%, knowledge work 62.0%. Examples: SWE-sweep 2.35, ProgramBench 16.5, AutomationBench v1.0.6 74.5, APEX-Agents 1.1 64.3, HLE-Diamond (text only) 68.3.
  - Availability: free tier in Prime Agent (free-tier traces are collected for Data Factory and will help train INTELLECT-4.1) and a paid tier. Day-0 support from Hugging Face, vLLM and OpenRouter.
- Links: model (MXFP8) https://huggingface.co/PrimeIntellect/INTELLECT-4 ; blog https://www.primeintellect.ai/blog/intellect-4 ; technical report https://www.primeintellect.ai/papers/intellect-4.pdf ; base https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base ; OpenRouter paid https://openrouter.ai/prime-intellect/intellect-4 ; OpenRouter free https://openrouter.ai/prime-intellect/intellect-4:free ; Prime Agent https://github.com/PrimeIntellect-ai/prime-agent ; Prime Inference docs https://docs.primeintellect.ai/inference/overview ; API keys https://app.primeintellect.ai ; prime-rl https://github.com/PrimeIntellect-ai/prime-rl ; verifiers https://github.com/PrimeIntellect-ai/verifiers ; nano-rlm https://github.com/PrimeIntellect-ai/nano-rlm ; renderers https://github.com/PrimeIntellect-ai/renderers . The card links BF16 weights at https://huggingface.co/PrimeIntellect/INTELLECT-4-bf16 ; that page returned HTTP 401 at check time.
- License: MIT (weights). prime-agent MIT; prime-rl Apache-2.0; verifiers MIT; renderers Apache-2.0; nano-rlm MIT.
- Size/hardware: HF repo 296.3 GB (44 safetensors shards, MXFP8); 284,334,567,511 safetensors parameters. Card vLLM example serves with `--tensor-parallel-size 4 --kv-cache-dtype fp8` and the `intellect4` tokenizer mode, reasoning parser and tool-call parser; support is on vLLM main and expected in vLLM 0.37.0.
- Pricing: OpenRouter lists prime-intellect/intellect-4 at $0.10 per 1M input tokens and $0.40 per 1M output tokens, context 1,048,576; prime-intellect/intellect-4:free at $0. Prime Inference is an OpenAI-compatible API (model id PrimeIntellect/INTELLECT-4).
- Release: Prime Intellect. Blog dated Dec 18, 2026. HF repo created Dec 17 2026 10:49pm CT, last modified Dec 18 2026 9:58pm CT; not gated.

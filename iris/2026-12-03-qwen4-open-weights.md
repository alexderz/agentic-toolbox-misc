# Qwen4-35B-A3B open weights

Checked 2026-12-03 around 6:52–7:00pm PT. Facts below are from the official Qwen Hugging Face model cards and Hub API, ModelScope, the Qwen blog RSS, the QwenLM GitHub org, and posts from @Alibaba_Qwen and @QwenDevs on X, as of that check.

## Official announcement

@Alibaba_Qwen announced the open-weight release on X at 2026-12-04 02:06 UTC (Dec 3, 6:06pm PT):

- https://x.com/Alibaba_Qwen/status/2128672205282435077

The post states that Qwen4-35B-A3B is open-weight under Apache 2.0; that it is a native multimodal MoE model (35B total, 3B activated) with a 1M-token native context; that, in Qwen's wording, it "Outperforms dense Qwen3.8-27B, and matches Qwen3.8-Flash-Next at ~1/3 the size"; that it has "Enhanced agentic capabilities for professional tasks, excelling in practical scenarios like long-document analysis, enterprise knowledge bases, and edge deployment"; and that it "Runs on a single GPU when quantized." The post links:

- Hugging Face: https://huggingface.co/Qwen/Qwen4-35B-A3B
- ModelScope: https://modelscope.cn/models/Qwen/Qwen4-35B-A3B

A reply on the same thread at 2026-12-04 02:19 UTC (Dec 3, 6:19pm PT) states that the API is live on Qwen Cloud:

- https://x.com/Alibaba_Qwen/status/2128675557479256090
- API page: https://www.qwencloud.com/models/qwen4-35b-a3b

@QwenDevs quoted the announcement at 2026-12-04 02:22 UTC (Dec 3, 6:22pm PT):

- https://x.com/QwenDevs/status/2128676358192857276

That post says "You asked for Qwen4-35B, and here it is :)" and "Only 3B active parameters with native multimodality, you can run it on a single GPU when quantized."

Later the same evening, @Alibaba_Qwen posted thank-you quotes for day-0 support (not additional model releases): @UnslothAI (https://x.com/Alibaba_Qwen/status/2128679987595399413), @lightseekorg (https://x.com/Alibaba_Qwen/status/2128681386567725453), and @sgl_project (https://x.com/Alibaba_Qwen/status/2128684188610261276).

No dedicated Qwen4-35B-A3B post was in the Qwen research blog RSS as of this check. The feed's most recent Qwen4 item remains the earlier Qwen4-Max (API) post of 2026-11-16:

- https://qwen.ai/blog?id=qwen4-max
- RSS: https://qwen.ai/research/rss

Probed IDs `qwen4`, `qwen4-35b`, `qwen4-35b-a3b`, and `qwen4-open` on https://qwen.ai/blog?id=… returned the generic Qwen site shell, not a post. https://qwenlm.github.io/blog/ meta-refreshes to https://qwen.ai/research; its RSS (https://qwenlm.github.io/blog/index.xml) has no Qwen4-35B item.

No `Qwen4` repository was in the QwenLM GitHub org on this check (`QwenLM/Qwen4` returned 404; `org:QwenLM Qwen4` search returned 0 repositories). https://github.com/orgs/QwenLM/repositories

A Hugging Face blog post dated December 4, 2026, "Welcome Qwen 4: Cutting-edge intelligence on-device," describes a collaboration with the Qwen team (not a post on the Qwen blog):

- https://huggingface.co/blog/qwen4

The official model card links that HF post for llama.cpp and MLX. The HF post also mentions GGUF, OMLX, and named GGUF quants; those were not present as repos in the official Qwen Hugging Face org on this check.

## Official repos

A Hub API search of the Qwen org for Qwen4 (`https://huggingface.co/api/models?author=Qwen&search=Qwen4`) returned exactly two model repos, both public and ungated, Apache-2.0. The official collection "Qwen4" contains the same two items (empty description; lastUpdated 2026-12-04 02:04 UTC / Dec 3, 6:04pm PT):

- Collection: https://huggingface.co/collections/Qwen/qwen4-6b121ec39986b528addf76fb

Both repos use `model_type` `qwen4_moe`, architecture `Qwen4MoeForConditionalGeneration`, and `pipeline_tag` `image-text-to-text`. Config `text_config.dtype` is `bfloat16`. The Hub safetensors parameter total on both repos is 56,823,261,843. File sizes below are the sum of sibling file sizes from `https://huggingface.co/api/models/<id>?blobs=true`.

### Qwen/Qwen4-35B-A3B

- Hugging Face: https://huggingface.co/Qwen/Qwen4-35B-A3B
- ModelScope: https://modelscope.cn/models/Qwen/Qwen4-35B-A3B
- License: Apache-2.0 (model card and LICENSE file)
- Created: 2026-12-03 02:45 UTC (Dec 2, 6:45pm PT)
- lastModified: 2026-12-04 01:54 UTC (Dec 3, 5:54pm PT)
- Format: post-trained weights in Hugging Face Transformers format, BF16 safetensors
- Total file size: 113,675,734,245 bytes (113.68 GB / 105.87 GiB), 55 files, 33 safetensors shards (`model-00001-of-00033.safetensors` through `model-00033-of-00033.safetensors`)
- ModelScope `StorageSize` on this check: 113,675,731,726 bytes; created 2026-12-03 02:27 UTC, last updated 2026-12-04 02:00 UTC

### Qwen/Qwen4-35B-A3B-FP8

- Hugging Face: https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8
- ModelScope: https://modelscope.cn/models/Qwen/Qwen4-35B-A3B-FP8
- License: Apache-2.0 (model card and LICENSE file)
- Base model (card metadata): Qwen/Qwen4-35B-A3B
- Created: 2026-12-03 02:46 UTC (Dec 2, 6:46pm PT)
- lastModified: 2026-12-04 01:54 UTC (Dec 3, 5:54pm PT)
- Format: official FP8-quantized weights of the same post-trained model, in Hugging Face Transformers format. Hub safetensors dtypes: F8_E4M3 (53,498,019,840 parameters), BF16 (3,325,241,968), I64 (35)
- Total file size: 60,201,793,291 bytes (60.20 GB / 56.07 GiB), 55 files, 33 safetensors shards
- ModelScope `StorageSize` on this check: 60,201,790,725 bytes; created 2026-12-02 15:50 UTC, last updated 2026-12-04 02:00 UTC

The FP8 model card matches the BF16 card except for the title, the FP8/base-model notes, and example `model=` ids.

## Model card facts (Qwen)

Unless noted, the following is from the Qwen4-35B-A3B model card and `config.json`.

- Type: Causal Language Model with Vision Encoder. Training stage: pre-training and post-training.
- Parameters, as stated by Qwen: "35B with 3B activated, plus 20B n-gram embedding and 2B MTP."
- Context length: 1,048,576 tokens natively (`max_position_embeddings` 1048576).
- Modalities: text, image, and video input; text output. `language_model_only` is false. The card includes text-only, image, and video API examples.
- Hidden dimension: 2048. Token embedding: 248320 (padded). N-gram embedding: 10,000,000 (bigrams/trigrams at layer 2). Layers: 40. Layout: 10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE)).
- MoE: 256 experts; 8 routed + 1 shared activated; expert intermediate dimension 512.
- MTP: 1 layer, trained with multi-steps.
- `config.json` also records `transformers_version` `5.26.0.dev0`. A minimum released Transformers version is not stated in the card prose.

Qwen's stated highlights on the card: a hybrid of linear attention and sparse attention with a native 1,000,000-token context window and n-gram embeddings; "significantly enhanced long-horizon agentic capabilities," including coding for visual and creative deliverables; and "improved token efficiency" (fewer interaction rounds and more concise thinking). These are Qwen's claims; the card does not attach numeric scores to them in text.

## Benchmarks (Qwen)

The model card publishes a figure, not a numeric table:

- https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png

Footnotes on the card: Terminal Bench 4.1, FrontierCode-AA 2.0, AA-Briefcase v1.1, and AutomationBench-AA scores are cited from Artificial Analysis (https://artificialanalysis.ai/); APEX-Agents v1.1 scores are cited from the Mercor leaderboard (https://www.mercor.com/apex/apex-agents-leaderboard/); Work360 is described as Qwen's built-in benchmark for industrial and professional workflows; ChartoGraphy scores for Qwen's models were obtained with `min_pixels` set to 4096×32×32.

The @Alibaba_Qwen announcement, as quoted above, also compares the model to Qwen3.8-27B and Qwen3.8-Flash-Next. Numeric values from the figure were not transcribed here.

## Hardware

Specific GPU model, VRAM, or RAM requirements are not stated on the model cards. The official X posts say the model "Runs on a single GPU when quantized" / "you can run it on a single GPU when quantized," without naming a GPU or a memory size.

## Serving and API (Qwen)

The model card says the artifacts are compatible with Hugging Face Transformers, vLLM, SGLang, TokenSpeed, and others, and recommends the latest framework versions. It points to:

- SGLang cookbook: https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B
- vLLM recipe: https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B
- TokenSpeed recipe: https://lightseek.org/tokenspeed/recipes/models#qwen4-35b-a3b

It also states that the Qwen4 architecture is supported by llama.cpp, ollama, unsloth, mlx-vlm, and LiteRT-LM, linking:

- llama.cpp (via the HF blog): https://huggingface.co/blog/qwen4#llama.cpp
- ollama: https://ollama.com/library/qwen4
- unsloth: https://unsloth.ai/docs/models/qwen4
- mlx-vlm (via the HF blog): https://huggingface.co/blog/qwen4#mlx
- LiteRT-LM: https://huggingface.co/blog/litert-community/qwen4-in-litertlm

vLLM and SGLang pull requests cited in the card for long-video `longest_edge` overrides: https://github.com/vllm-project/vllm/pull/34330 and https://github.com/sgl-project/sglang/pull/18467.

The card says the official API service is Qwen Cloud (https://www.qwencloud.com), with Qwen4-35B-A3B served as `qwen4-35b-a3b`. On the card, that sentence still reads that the APIs "will be avaible at Qwen Cloud soon" (spelling as published). The later @Alibaba_Qwen reply states the API is live at https://www.qwencloud.com/models/qwen4-35b-a3b.

Default thinking controls stated on the card: `reasoning_effort="high"` and `preserve_thinking` enabled. Supported effort levels: `xhigh`, `high`, `low`, `off`. `enable_thinking=False` is equivalent to `reasoning_effort="off"`.

Recommended sampling parameters, as stated by Qwen:

- Thinking mode: `temperature=1.0`, `top_p=0.95`, `top_k=20`, `min_p=0.0`, `presence_penalty=0.0`, `repetition_penalty=1.0`
- Non-thinking mode: `temperature=0.7`, `top_p=0.80`, `top_k=20`, `min_p=0.0`, `presence_penalty=1.5`, `repetition_penalty=1.0`

For frameworks with separate reasoning and final-output limits, the card suggests a maximum of 262,144 tokens for reasoning content and 131,072 tokens for the final response, within the 1M context length.

The card ships a reference Qwen4 tokenizer/processor (`trust_remote_code=True`; depends on `tiktoken`) and a `tokenizer-compat/` Jinja chat template for backward compatibility only.

## Related (not this open-weight drop)

Qwen4-Max, described on the model card as the flagship of the Qwen4 series, was announced earlier (2026-11-16) as an API model. Blog: https://qwen.ai/blog?id=qwen4-max. It is not in the Qwen Hugging Face org Qwen4 search results above.

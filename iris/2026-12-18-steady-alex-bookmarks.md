# Steady_Alex bookmarks, 2026-12-18

Account @Steady_Alex (default X connector, id 2093905271701590017). Times are America/Chicago (CST, UTC-6).

## 3:53pm run (~3:53pm CT, 2026-12-18)

1 new bookmark, 0 memes. Moodils 1.

### Moodils

**strata-nemochonk sm_86 rewrite for Mistral 5 Nano on RTX 3090 (@superalesha)**
- Post: https://x.com/superalesha/status/2133898466325917838 (id 2133898466325917838; posted Dec 18 2026 6:13am CT). Post says the author rewrote the strata-nemochonk custom sm_86 CUDA kernels and live expert cache with inline GPU prefill warming, running Mistral 5 Nano (95B-A7B, 59 GiB MXFP4) on used PCIe 3.0 RTX 3090 GPUs: 1x 3090 (24 GB + RAM offload) 21 to 99.5 tok/s on 2K prompts, up to 108.5; 2x 3090 (48 GB) 43 to 157 tok/s, up to 173 real and 182 peak; 3x 3090 (72 GB) 188 decode, 5,980 8K prefill; 4x 3090 (TP=4, no NVLink) 97 to 346 decode tok/s, 318 at 8K context, 5,462 prompt processing. Post says 36/36 KL divergence tests under 0.008 vs stock BF16 reference and 4,990/4,990 exact frozen token parity; a Q4 dense-weights experiment reached KL 0.022 and was dropped for Q6 dense + MXFP4 experts. The post says code and commands are in the reply.
- Reply: https://x.com/superalesha/status/2133898520499458479 (Dec 18 2026 6:13am CT): "Full open-source sm_86 CUDA rewrite + exact 1x-4x RTX 3090 launch presets" https://github.com/alesha-pro/Strata/tree/mistral5-nano-sm86 ; "Turnkey Hugging Face pack (untouched 59 GiB MXFP4 weights + 1 MB reversible uncensored control vector, 0/64 refusals)" https://huggingface.co/alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata
- What: branch mistral5-nano-sm86 of alesha-pro/Strata, a fork of Niko1221/Strata. Branch README: custom Ampere (sm_86) CUDA and CPU-offload optimization of strata-nemochonk for Mistral 5 Nano (mistralai/NemoChonk-Nano-95B-A7B-Preview); loads official safetensors and Tekken tokenizer directly, no GGUF conversion. 1x/2x offload engine: inline device-to-device prefill cache warm, async CPU-lane admission on an AVX2 grouped Q8 MXFP4 CPU lane, probability-gated adaptive MTP. 3x/4x: custom sm_86 kernels (Q6_B32 and small-K Q8 dense, MXFP4 decode/prefill, WY32 GDP, MQA, DSA top-K); 4x uses TP=4 with direct P2P butterfly all-reduce over PCIe 3.0 and full CUDA Graph capture. Dense weights packed as Q6 (`--dense-quant q6all`). Opt-in runtime NCV1 control-vector projection (`--cvec`). Build: CMake with `-DCMAKE_CUDA_ARCHITECTURES=86`, CUDA 12.6+. SM86_FINAL.md: presets target 24 GiB Ampere cards, CUDA 12.6 and an 8,704-token context. The branch README names the upstream Strata base as d0rc/Strata (branched from commit 5434229); that URL returned 404 at check time, and GitHub lists the fork parent as Niko1221/Strata.
- Benchmarks (branch README; 1-4x RTX 3090 24 GB, PCIe 3.0 x16, P2P enabled, no NVLink; AMD EPYC 7642, 8-channel DDR4, CUDA 12.6, ctx=8704), p2048 Base / MTP, stock -> final: 1x 28.0 / 21.0 -> 80.8 / 99.5 tok/s; 2x 49.5 / 43.5 -> 109.7 / 157.4; 3x 63.3 / 81.3 -> 129.0 / 177.8; 4x 62.9 / 79.6 -> 214.5 / 299.9. Real/peak MTP: 1x 95-99 and 103.7-108.5 warmed; 2x 173.5 real, 182.2 p512; 3x 187.6 p512; 4x 346.3 p512, 318.4 at 8K. Prefill: 1x 356 (2K); 3x 4,196 (2K) / 5,980 (8K); 4x 5,462. VRAM hit: 1x 88.8-94.6%; 2x 99.4-99.7%; 3x and 4x 100%. Max mean KL: 0.0059 / 0.0066 / 0.0063 / 0.0077.
- Links: post https://x.com/superalesha/status/2133898466325917838 ; reply https://x.com/superalesha/status/2133898520499458479 ; branch https://github.com/alesha-pro/Strata/tree/mistral5-nano-sm86 ; branch README https://github.com/alesha-pro/Strata/blob/mistral5-nano-sm86/README.md ; build and presets doc https://github.com/alesha-pro/Strata/blob/mistral5-nano-sm86/engine/src/nemochonk/SM86_FINAL.md ; fork https://github.com/alesha-pro/Strata ; upstream https://github.com/Niko1221/Strata ; model https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview ; HF pack https://huggingface.co/alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata
- License: MIT (alesha-pro/Strata). Model weights: Mistral 5 Ecosystem Open-Weight License (mistralai/NemoChonk-Nano-95B-A7B-Preview; the HF pack carries the same license, LICENSE.md).
- Size/hardware: Mistral 5 Nano checkpoint about 59 GiB MXFP4 (HF pack total 63.33 GB including the 1 MB control vector). RTX 3090 24 GB cards: 1x with RAM offload, 2x (48 GB) with RAM offload, 3x (72 GB) fully VRAM resident, 4x (96 GB) TP=4. SM86_FINAL.md: on one card with MTP, allow about 46.2 GiB for host expert data alone in RAM. Test rig: AMD EPYC 7642, 8-channel DDR4, CUDA 12.6.
- Release: branch commits "Add sm_86 CUDA rewrite for Mistral 5 Nano 95B-A7B (1x to 4x RTX 3090)" 347f7427, Dec 18 2026 4:55am CT, and "Add opt-in NCV1 control-vector projection (--cvec) for split and TP=4" 5876228b, Dec 18 2026 6:12am CT (branch head). Earlier nemochonk commits on the branch include e3ecf5e0 "native zero-GGML Mistral NemoChonk-Nano-95B engine" (Dec 17 2026 1:33pm CT). No release tag for the branch. HF pack created Dec 18 2026 6:00am CT. By alesha-pro (GitHub) / @superalesha (X).

## 7:49pm run (~7:49pm CT, 2026-12-18)

5 new bookmarks, 0 memes. Cool tech to try 1, Moodils 3, For Workbench 1.

### Cool tech to try

**FLiTo (Apple)**
- Post: https://x.com/victormustar/status/2133134352045531594 (id 2133134352045531594; @victormustar; posted Dec 16 2026 3:37am CT). Post: Apple released FLiTo on Hugging Face; turns a single image into a 3D object in 1 step, 0.2s on a B200 and 3.2s on a MacBook Pro M5 Max. Author replies link the HF Space https://huggingface.co/spaces/townbox/FLiTo , the model https://huggingface.co/apple/FLiTo and the project page https://apple-aiml-research.github.io/ml-flito/
- What: FLiTo is Apple's fast one-step image-to-3D model, distilled from LiTo (Surface Light Field Tokenization, ICLR 2026). It generates the latent tokens of LiTo's tokenizer, which decodes them into 3D Gaussians with view-dependent appearance, and into meshes. Input images 518 x 518. HF files: flito_1step.ckpt (4.1 GB), flito_4step_dmdinit.ckpt (3.6 GB), flito_4step_mfinit.ckpt (4.1 GB), plus LiTo teachers and tokenizers. The card's arXiv link is a placeholder (arxiv.org/abs/XXXX.XXXXX).
- Links: model https://huggingface.co/apple/FLiTo ; code https://github.com/apple-aiml-research/ml-flito ; project page https://apple-aiml-research.github.io/ml-flito/ ; Space https://huggingface.co/spaces/townbox/FLiTo ; LiTo https://github.com/apple/ml-lito
- License: checkpoints under the Apple Machine Learning Research Model license (HF license apple-amlr; research purposes). Code repo LICENSE is Apple's own license (GitHub license field NOASSERTION). Code downloads DINOv2 (Apache-2.0); the demo's default background remover BRIA RMBG-2.0 is non-commercial only (ACKNOWLEDGEMENTS).
- Size/hardware: HF repo total 33.52 GB. 1-step generator runtime from input image to 3D Gaussians: 0.2 s B200, 0.2 s H100, 3.2 s M5 Max. Code runs on macOS 14+ Apple silicon (MLX, demo) or Linux with an NVIDIA GPU (driver for CUDA 12.8, R570 or newer; CUDA extensions compiled for compute capabilities 8.0, 9.0, 10.0). Environment managed by pixi (Python 3.11, PyTorch 2.9.1).
- Release: Apple. HF repo created Dec 14 2026 2:22pm CT, last modified Dec 17 2026 1:20am CT, not gated. GitHub repo created Dec 15 2026, 305 stars at check time.

### Moodils

**Comfy Tatami (Comfy Org)**
- Post: https://x.com/alexisrolland/status/2133307244985147838 (id 2133307244985147838; @alexisrolland; posted Dec 16 2026 3:04pm CT). Quotes @ComfyUI announcement https://x.com/ComfyUI/status/2133300358457999598 (Dec 16 2026 2:36pm CT). Post links model https://huggingface.co/Comfy-Org/Comfy-Tatami and blog https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material
- What: Comfy's first in-house open-weight model. One texture image in, PBR maps out: base color, normal (DirectX convention), height, roughness and ambient occlusion; no metalness in this release. Five LoRAs, one per map, fine-tuned from Marigold V2 LoRAs on Qwen-Image-Edit-2509. Training data: 3,543 Quixel Megascans materials and 2,869 MatSynth materials; LoRA rank 128 on a 4-bit base. Release also adds native seamless tiling nodes, image-to-material and text-to-material template workflows, and a Texture generator app in Comfy Desktop.
- Links: model https://huggingface.co/Comfy-Org/Comfy-Tatami ; blog https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material ; image-to-material workflow https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_tatami_i2mat.json ; text-to-material workflow https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_tatami_t2mat.json ; Comfy Cloud https://cloud.comfy.org/?share=7fbfcf19af7f ; base Marigold V2 https://huggingface.co/huawei-bayerlab/marigold-v2-0 ; base Qwen-Image-Edit https://huggingface.co/Qwen/Qwen-Image-Edit-2509
- License: Apache-2.0 (HF card).
- Size/hardware: HF repo total 29.87 GB: diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors 20.499 GB, five LoRAs 1.704 GB each, three Marigold V2 VAEs 0.254 GB each, three conditioning embeddings. Runs in ComfyUI.
- Release: Comfy Org / Alexis Rolland; blog dated Dec 16, 2026. HF repo created Dec 6 2026 7:45pm CT, last modified Dec 17 2026 4:09am CT, not gated.

**Muse Glimmer 1.5 (Meta)**
- Post: https://x.com/alexandr_wang/status/2134033542409601057 (id 2134033542409601057; @alexandr_wang; posted Dec 18 2026 3:10pm CT), thread 1/3. 2/ says shorter reasoning traces and fewer tool calls, and with 4-bit weights and a compressed KV cache it fits 1M+ tokens of context in 32 GB on supported hardware. 3/ links http://dev.meta.ai , https://research.meta.ai/blog/muse-glimmer-1-5 and http://dev.meta.ai/platform/models/download/muse-glimmer-1-5 (Meta sign-in).
- What: Muse Glimmer 1.5 is Meta Superintelligence Labs' 30B-parameter dense multimodal language model with a perception encoder, for agentic workflows and coding with local deployment. Same architecture as Muse Glimmer 1.0 (meta-models/Muse-Glimmer-30B, Aug 2026). Card: ~29.6B parameters including vision encoder; 52 layers; [Local, Local, Local, Global] attention, sliding window 2048; ~1.8B ViT-G/14 perception encoder; context 1M+; input text, image, video; output text; knowledge cutoff 2026-02-28. Controllable reasoning effort low to xhigh. Ships with INT4 and NVFP4 quantized checkpoints and DFlash-2 drafters. Meta blog AA Intelligence Index v5.0.2: 34 (Muse Glimmer 1.0: 6). muse-inference: open-source local inference engine (PyTorch, ExecuTorch, Helion). Supported runtimes per Meta: llama.cpp, ExecuTorch, vLLM, SGLang; fine-tuning with TorchTitan.
- Links: model https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B ; collection https://huggingface.co/collections/meta-models/muse-glimmer-15 ; GGUF https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF ; INT4 https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 ; NVFP4 https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 ; ExecuTorch https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-ExecuTorch ; getting started https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md ; usage policy https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md ; blog https://research.meta.ai/blog/muse-glimmer-1-5 ; muse-inference https://github.com/meta-models/muse-inference ; dev.meta.ai https://dev.meta.ai ; previous version https://huggingface.co/meta-models/Muse-Glimmer-30B
- License: Apache-2.0 (HF tags; model card), with Meta usage policy. muse-inference Apache-2.0.
- Size/hardware: BF16 HF repo 59.58 GB (12 shards; 29,776,626,688 safetensors parameters). Getting started guide: GGUF (Q4_K + mmproj) 17.4 GB + 1.9 GB drafter; NVFP4 17.4 GB + 1.9 GB; INT4 16.0 GB + 1.8 GB; BF16 59.6 GB + 5.5 GB. Meta blog: weights + 1M KV cache ~22.1 GiB (INT4) and ~21.8 GiB (NVFP4), excluding ~2.5-3.5 GiB runtime buffers; 24 GiB GPUs fit 512K context, or 1M with vision encoder CPU offloading. INT4 targets Apple Silicon, pre-Blackwell NVIDIA, AMD and Intel GPUs, CPUs; NVFP4 targets NVIDIA Blackwell+ GPUs.
- Release: Meta blog dated December 18, 2026; X thread Dec 18 2026 3:10pm CT. HF repos created Dec 10 2026; BF16 repo last modified Dec 18 2026 3:19pm CT; not gated.

**AtomicChat uncensored GGUFs for Muse Glimmer 1.5 30B (AtomicChat)**
- Post: https://x.com/atomic_chat_hq/status/2134064194043736527 (id 2134064194043736527; @atomic_chat_hq; posted Dec 18 2026 5:12pm CT). Post links https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF
- What: experimental GGUF edition of Meta's Muse Glimmer 1.5 30B with a refusal-direction edit baked in, plus a rank-1 LoRA adapter for the standard GGUFs. Card: rank-1 refusal-direction ablation on all 105 residual-stream write sites (attention output and FFN down projections of all 52 blocks, plus token embedding), directions at residual row 32 from English and Russian harmful/harmless prompts, strength 1.0. Tested with llama.cpp commit af0cdb0a1e50. Card refusal probe on 32 prompts: no refusals; full MMLU, XSTest and thinking-budget measurements not in this first build.
- Links: repo https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF ; standard AtomicChat GGUFs https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF ; base https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B ; Atomic Chat app https://atomic.chat/ ; Atomic-Chat code https://github.com/AtomicBot-ai/Atomic-Chat
- License: Apache-2.0 (HF card), with Meta's usage policy.
- Size/hardware: HF repo total 195.83 GB. Files (GB): IQ2_XXS 7.96, IQ2_XS 8.71, IQ2_S 9.13, IQ2_M 9.85, Q2_K 10.69, IQ3_XXS 11.14, IQ3_S 12.52, Q3_K_M 13.68, IQ4_XS 15.22, Q4_K_M 16.94, Q5_K_M 19.81, Q6_K 22.87, Q8_0 29.61; LoRA 0.01; mmproj BF16/F16 3.85 each. Card top-1 agreement / mean KL vs original BF16: Q4_K_M 94.007% / 0.03309; IQ4_XS 93.854% / 0.03200; IQ2_XXS 75.574% / 0.50875. Speeds measured on one H100 SXM5 80 GB. Post says it runs locally on 16GB RAM. Runs with llama.cpp.
- Release: AtomicChat; HF repo created Dec 18 2026 4:33pm CT.

### For Workbench

**GNM Prediction (Google)**
- Post: https://x.com/soyposmoderno/status/2133665564845621403 (id 2133665564845621403; @soyposmoderno; posted Dec 17 2026 2:48pm CT). Post: Google released GNM Prediction, converting images and video into expressive 3D meshes, with artist-friendly OpenXR blendshapes. Author reply links https://google.github.io/GNM/ and says the license is Apache 2.0 (https://github.com/google/gnm/blob/main/LICENSE).
- What: GNM Prediction is an open-source inference and optimization suite in the GNM (Generative aNthropometric Model) ecosystem that converts RGB images and monocular video into expressive 3D GNM Head meshes. Components: GNM Landmarks Regressor (729 dense 2D facial and intraoral landmarks with uncertainty; vit_large and edge_xxs presets), GNM Mesh Regressor (feed-forward vit_large predicting identity, expression and pose), JAX Fitter (refines against 2D landmarks), and OpenXR Mapper (converts expression parameters into 68 OpenXR blendshape parameters). GNM Head is a parametric 3D head model with controllable eyes, teeth and tongue (technical report arXiv 2607.23687). google/GNM repo news: Dec 17 2026, GNM Prediction is the first release in the perception stack.
- Links: repo https://github.com/google/GNM ; prediction README https://github.com/google/GNM/blob/main/gnm/prediction/README.md ; site https://google.github.io/GNM/ ; prediction page https://google.github.io/GNM/prediction/ ; Colab demo https://colab.research.google.com/github/google/gnm/blob/main/gnm/prediction/demos/gnm_prediction_demo.ipynb ; GNM v4 weights https://huggingface.co/google/gnm-v4 ; expression mapper https://huggingface.co/google/gnm-expression-mapper-v4 ; technical report https://arxiv.org/abs/2607.23687 ; XR demo https://xrblocks.github.io/docs/samples/GNM-Head/ ; Kaggle https://www.kaggle.com/models/google/gnm-v4
- License: Apache-2.0 (repo and HF).
- Size/hardware: prediction README model sizes: GLR vit_large ~1.6 GB TFLite, GLR edge_xxs ~33 MB, GMR vit_large ~1.9 GB, OpenXR Mapper ~2.7 MB. google/gnm-v4 HF repo 0.09 GB (gnm_head.npz 0.054 GB, gnm_openxr_head.npz 0.034 GB). Requires Python 3.12+; rendering uses Mitsuba; video examples need ffmpeg. CI on Linux, macOS and Windows.
- Release: Google; announced on X Dec 17 2026 2:48pm CT. google/gnm-v4 created Dec 15 2026 9:45am CT; google/gnm-expression-mapper-v4 created Dec 16 2026 5:01am CT. Repo google/GNM created Mar 23 2026, 2,190 stars at check time.

## 11:52pm run (~11:52pm CT, 2026-12-18)

6 new bookmarks, 0 memes. tech updates 1, Moodils 4, For Workbench 1.

### tech updates

**Project Maya v1.2.30 (Peasant Smith / mw00)**
- Post: https://x.com/PeasantSmith/status/2134147210929738135 (id 2134147210929738135; @PeasantSmith; posted Dec 18 2026 10:42pm CT). Post links release notes https://github.com/mw00/project-maya/releases/tag/v1.2.30
- What: release of Project Maya, a local inference engine/server for several model families, NVIDIA, AMD Radeon and Intel Arc. Release notes describe it as a multi-engine release covering Mistral 5 Nano (NemoChonk-Nano-95B-A7B-Preview), Qwen4-35B-A3B, Inkling 2 and Hy4-Flash.
  - Mistral 5 Nano: full 1M-token context with dynamic KV cache (`--kv auto`, new default): f16 KV up to 512K, converted in place to q8 past 524,288 tokens, saving 3–4+ GiB KV memory per GPU at 1M. KV cache streaming (`--kv-streaming auto` / `--kv-resident N`) for single-GPU setups. 3× V100 TP=3 Maya-L: decode 131.3 tok/s (+32.6% vs v1.2.29), 2K prompt 3,095 tok/s (+142.7%), 8K prompt 3,550 tok/s (+176.8%). Intel Arc multi-card Linux support; startup P2P verification with fallback; ROCm 7.2 / clang 21 build fix.
  - Hy4-Flash: copy drafting with verify windows up to 16 tokens; +50–67% decode on repetitive and code-editing workloads, up to 126.5 tok/s on Mixed Halo+XTX, 23/23 bit-exact greedy parity.
  - Qwen4-35B-A3B: faster NVIDIA FITQ prefill, live Monitor VRAM map and speculation telemetry, Intel multi-Arc setup.
  - Inkling 2: EXL3 pack support on NVIDIA (Mini), drafter vocabulary shortlist, opt-in split tensor parallel (`IK2_SPLIT_TP=1`), Intel Arc SYCL fix.
- Links: release https://github.com/mw00/project-maya/releases/tag/v1.2.30 ; repo https://github.com/mw00/project-maya ; all releases https://github.com/mw00/project-maya/releases
- License: MIT (repo LICENSE).
- Size/hardware: NVIDIA (incl. Tesla V100), AMD Radeon, Intel Arc.
- Release: GitHub v1.2.30 published Dec 18 2026 6:21pm CT, marked Latest. Previous: v1.2.29 Dec 18 11:33am CT.

### Moodils

**OBLITERATUS NemoChonk-Nano-95B-A7B-OBLITERATED**
- Post: https://x.com/LYSIOS/status/2133791233541886197 (id 2133791233541886197; @LYSIOS; posted Dec 17 2026 11:07pm CT). Post links the safetensors and GGUF repos.
- What: abliterated (refusal-removed, no LoRA) derivative of mistralai/NemoChonk-Nano-95B-A7B-Preview (Mistral 5 Nano Preview; 95.2B total / 6.7B active; hybrid Mamba/Attention MoE), by Pliny (OBLITERATUS), built with OBLITERATUS. Card: JailbreakBench-50 compliance 4.0% → 92.0%; 90.26% compliance on an 842-prompt adversarial set. Paired vs stock: WMDP-Cyber maj@3 +5.50pp (70.00%), GPQA-Diamond 3-epoch mean +0.68pp, overall maj@3 +3.01pp (72.11%). Card recommends temperature 0.4, top_p 0.95, max_tokens ≥ 2048, empty system prompt.
- Links: model https://huggingface.co/OBLITERATUS/NemoChonk-Nano-95B-A7B-OBLITERATED ; GGUF https://huggingface.co/OBLITERATUS/NemoChonk-Nano-95B-A7B-OBLITERATED-GGUF ; base https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- License: Mistral 5 Ecosystem Open-Weight License (HF license "other", license_name mistral-5-ecosystem-open-weight-license).
- Size/hardware: safetensors repo 63.33 GB (4 consolidated shards); GGUF repo 61.40 GB: MXFP4 GGUF in 2 shards (44.51 + 13.51 GB) and mmproj BF16 3.38 GB. Card: ~63 GB weights, runs on 1× H200 with the Mistral 5 NemoChonk vLLM build (`--tokenizer-mode mistral --config-format mistral --load-format mistral`); GGUF needs llama.cpp master with NemoChonk / Mistral 5 support.
- Release: OBLITERATUS. Safetensors repo created Dec 17 2026 5:35pm CT; GGUF repo created Dec 17 2026 10:39pm CT; both last modified Dec 18 2026 5:06pm CT; not gated.

**Unsloth GGUF of NemoChonk-Nano-95B-A7B-Preview**
- Post: https://x.com/unbug/status/2134001453987725378 (id 2134001453987725378; @unbug; posted Dec 18 2026 1:02pm CT). Post text: "GGUF is out", links https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF
- What: Unsloth GGUF builds of Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview; 95.2B total / 6.7B active; 1M context; text and image input). The card is the base model card.
- Links: repo https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF ; base https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview ; Unsloth https://github.com/unslothai/unsloth
- License: Mistral 5 Ecosystem Open-Weight License.
- Size/hardware: repo total 126.77 GB. UD-Q4_K_XL 53.38 GB (49.52 + 3.86 GB, 2 shards); UD-Q8_K_XL 58.02 GB (49.96 + 8.06 GB, 2 shards); mmproj BF16 3.38 GB, mmproj F16 3.34 GB; MTP Q8_0 3.53 GB, MTP BF16 5.11 GB. Base card: 1× H100 or H200.
- Release: Unsloth; HF repo created Dec 18 2026 5:27am CT, last modified Dec 18 2026 6:49am CT; not gated.

**Nemotron-Labs Cascade-3-30B-A3B (NVIDIA)**
- Post: https://x.com/_weiping/status/2134074016571027905 (id 2134074016571027905; @_weiping; posted Dec 18 2026 5:51pm CT). Post links https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B ; says training data and technical report are forthcoming.
- What: open 30B MoE model (~3B active) for agentic coding. Card: 31,577,937,344 parameters; NemotronH (nemotron_h); 52 layers (23 Mamba, 23 MoE, 6 attention); 128 routed experts, 6 per token, plus 1 shared; vocab 131,072; config context 1,048,576. Post-trained from nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16, the same base as Nemotron-Cascade 2, with Cascade RL and multi-domain on-policy distillation (MOPD); trained on nearly 1M environments and tasks across SWE, terminal use, front-end coding, cybersecurity and 3D creation. Card scores include SWE Verified 75.7, SWE Multilingual 73.1, SWE Pro V1 59.4, Terminal Bench 2.1 85.3, NL2Repo 55.6, CyberGym 74.5, GPQA-Diamond 84.8. Supports mini-swe-agent, Claude Code, OpenCode, OpenHands.
- Links: model https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B ; blog https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/ ; base https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16 ; previous generation https://huggingface.co/nvidia/Nemotron-Cascade-2-30B-A3B ; collections https://huggingface.co/collections/nvidia/nemotron-cascade and https://huggingface.co/collections/nvidia/nemotron-cascade-2 ; license https://openmdw.ai/license/1-1/
- License: OpenMDW License Agreement, version 1.1 (OpenMDW-1.1).
- Size/hardware: HF repo 63.18 GB (13 BF16 safetensors shards). Card quick start: vLLM ≥ 0.25.1, `--tensor-parallel-size 1`, bf16, `--max-model-len 1048576`. Test hardware: 1–8× H100, 1–8× H200, GB200.
- Release: NVIDIA (Nemotron Labs), blog published December 18, 2026. HF repo created Dec 17 2026 11:31pm CT, last modified Dec 18 2026 6:12pm CT; not gated.

**Project Maya v1.2.28 (Peasant Smith / mw00)**
- Post: https://x.com/PeasantSmith/status/2133952427225227474 (id 2133952427225227474; @PeasantSmith; posted Dec 18 2026 9:48am CT). Post links https://github.com/mw00/project-maya/releases/tag/v1.2.28
- What: release notes: speed-ups for Mistral 5 Nano (NemoChonk-Nano-95B-A7B-Preview) Maya-M (IQ3_S, KL 0.0197) and Maya-S (IQ2_M, KL 0.0444) across AMD, NVIDIA and Intel Arc; faster CPU/GPU IQ kernels; Maya-L (MXFP4) outputs stay bit-exact vs v1.2.27. Full 16-bit (f16) KV cache by default at every context length (q8 via `--kv q8`); f16 KV 2.81 GiB at 256K, 11.25 GiB at 1M. Monitor shows live MTP drafting acceptance. Other models and engines unchanged from v1.2.27. Examples: 3× V100 TP=3 Maya-M 149.3 tok/s MTP decode; Intel Arc B580 (12 GB + 64 GB RAM) Maya-M 27.3 tok/s.
- Links: release https://github.com/mw00/project-maya/releases/tag/v1.2.28 ; repo https://github.com/mw00/project-maya
- License: MIT.
- Release: GitHub v1.2.28 published Dec 18 2026 9:03am CT.

### For Workbench

**OpenHack pentest harness open-sourced (OpenHack)**
- Post: https://x.com/openhack/status/2133924673519800465 (id 2133924673519800465; @openhack; posted Dec 18 2026 7:57am CT), thread 1/n. Thread 4/ links https://github.com/openhackai/openhack ; 2/ links https://openhack.com/benchmarks
- What: OpenHack, a local AI security scanner: source-code review plus, from v2.1.0, pentests of running web apps. README: pentests run in a Docker sandbox whose only exit is a proxy limited to in-scope hosts; each finding is validated separately and gets a proof of concept; pentest requests carry an `X-OpenHack-Engagement` header. Providers: OpenAI API key, Anthropic API key, Morph API key, custom OpenAI-compatible endpoint (e.g. OpenRouter, LiteLLM, vLLM, Ollama, LM Studio), or Codex / Claude Code subscription via the provider CLI. Dashboard at http://127.0.0.1:6969. Standalone builds for macOS (arm64, x64) and Linux (arm64, x64, glibc). Written in TypeScript and Python (Bun). README mentions a separate OpenHack Pro enterprise product.
- Links: repo https://github.com/openhackai/OpenHack ; site https://openhack.com ; benchmarks https://openhack.com/benchmarks ; release v2.1.1 https://github.com/openhackai/OpenHack/releases/tag/v2.1.1 ; releases https://github.com/openhackai/OpenHack/releases
- License: AGPL-3.0 (repo relicensed AGPL-3.0-only Nov 23 2026).
- Size/hardware: macOS or Linux; Docker required for pentests, not for source scans.
- Release: OpenHack. Repo created May 23 2026. v2.1.0 (adds pentests) published Dec 18 2026 7:53am CT; v2.1.1 published Dec 18 2026 5:43pm CT; 1,627 stars at check time.

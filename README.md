# Inference Engineering Atlas

**Everything you need to understand, build and run fast LLM inference: the engines, the kernels, the papers, the people, and a path through all of it.**

Curated by [Shridhar](https://x.com/Shridharr21) while learning in public. Every entry is something I'd actually send a friend.

[Map](README.md) · [Learning path](learning-path.md) · [Engines & tools](engines.md) · [Papers](papers.md) · [Learn](learn.md) · [Community](community.md) · [Careers](careers.md)

---

## The field on one page

Inference engineering is the job of making a trained model answer fast, reliably and cheaply. The stack, from the metal up:

| Layer | What lives here | Start with |
|---|---|---|
| **Hardware** | GPUs and accelerators; memory bandwidth decides decode speed | [Blackwell](https://www.nvidia.com/en-us/data-center/gb300-nvl72/), [TPU](https://cloud.google.com/tpu), [MI455X](https://www.amd.com/en/products/accelerators/instinct/mi400.html) |
| **Kernels** | Attention, GEMM, MoE, sampling | [FlashAttention](https://github.com/Dao-AILab/flash-attention), [FlashInfer](https://github.com/flashinfer-ai/flashinfer), [Triton](https://github.com/triton-lang/triton) |
| **Engine** | Scheduling, KV cache, batching, speculative decoding | [vLLM](https://github.com/vllm-project/vllm), [SGLang](https://github.com/sgl-project/sglang), [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM), [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| **KV / cache layer** | Prefix reuse, offload, KV transfer between machines | [LMCache](https://github.com/LMCache/LMCache), [Mooncake](https://github.com/kvcache-ai/Mooncake), [NIXL](https://github.com/ai-dynamo/nixl) |
| **Orchestration** | Disaggregated prefill/decode, KV-aware routing, autoscaling | [Dynamo](https://github.com/ai-dynamo/dynamo), [llm-d](https://github.com/llm-d/llm-d), [AIBrix](https://github.com/vllm-project/aibrix) |
| **Measurement** | TTFT, TPOT, p99, goodput, cost per 1M tokens | [InferenceX](https://inferencex.semianalysis.com), [MLPerf](https://mlcommons.org/benchmarks/inference), [Artificial Analysis](https://artificialanalysis.ai/leaderboards/providers) |

## Five ideas that explain most of it

1. **Prefill is compute-bound, decode is memory-bandwidth-bound.** Most optimizations attack one or the other. ([brrr](https://horace.io/brrr_intro.html), [kipply](https://kipp.ly/transformer-inference-arithmetic/))
2. **The KV cache is the scarce resource.** Paging it ([PagedAttention](https://arxiv.org/abs/2309.06180)) and reusing it ([RadixAttention](https://arxiv.org/abs/2312.07104)) decide how many users fit on a GPU.
3. **Schedule per token, not per request.** Continuous batching ([Orca](https://www.usenix.org/conference/osdi22/presentation/yu)) and chunked prefill ([Sarathi-Serve](https://arxiv.org/abs/2403.02310)) keep the GPU busy without stalling users.
4. **Fewer bytes per token wins.** Quantization ([AWQ](https://arxiv.org/abs/2306.00978), FP8, NVFP4) and speculative decoding ([EAGLE-3](https://arxiv.org/abs/2503.01840)) cut memory traffic per generated token.
5. **Split the phases at scale.** Disaggregated prefill/decode ([DistServe](https://arxiv.org/abs/2401.09670), [Mooncake](https://arxiv.org/abs/2407.00079)) lets each phase run on hardware and parallelism suited to it.

## What changed in 2026

- **Engines became companies.** Inferact (vLLM creators) raised a $150M seed in Jan; RadixArk (SGLang creators) raised $100M in May. ([source](https://techcrunch.com/2026/01/22/inference-startup-inferact-lands-150m-to-commercialize-vLLM))
- **The stack hit 1.0.** llm-d 1.0 (20 Oct), SGLang v1.0 (4 Dec) and the SGLang Consortium (12 Nov) with NVIDIA, AMD, Google, Meta and others. ([source](https://www.lmsys.org/blog/2026-12-04-sglang-v1))
- **Disaggregation is the default.** Separate prefill, decode and encoder pools: Dynamo on SageMaker, Cerebras GPU-prefill + WSE-decode, vLLM encoder disaggregation. ([source](https://vllm.ai/blog/2026-11-11-encoder-disaggregation-epd))
- **FP4 everywhere.** NVFP4/MXFP8 weights and KV cache across TRT-LLM, FlashInfer and ThunderKittens; FlashAttention-4 targets Blackwell. ([source](https://www.together.ai/blog/flashattention-4))
- **Hardware diversified.** vLLM and SGLang on TPU (Oct), AMD MI455X shipping, Rubin in MLPerf v6.1, NVIDIA licensing Groq's LPU tech. ([source](https://developers.googleblog.com/announcing-new-vllm-and-sglang-inference-engines-on-tpu/))
- **Agents drive design.** KV tiering and offload (LMCache, Mooncake, HiCache), 1M-context agent benchmarks, block-diffusion speculative drafters. ([source](https://inferencex.semianalysis.com))
- **Consolidation.** TGI in maintenance mode, LoRAX archived, Cloudflare moved from its own Infire engine to SGLang and vLLM. ([source](https://blog.cloudflare.com/open-sourcing-infire/))

## If you only read five things

1. [Making Deep Learning Go Brrrr](https://horace.io/brrr_intro.html), Horace He
2. [Efficient Memory Management for LLM Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
3. [Inside vLLM](https://www.aleksagordic.com/blog/vllm), Aleksa Gordić
4. [Inference Engineering](https://www.baseten.co/inference-engineering/), Philip Kiely
5. [How to Scale Your Model](https://jax-ml.github.io/scaling-book/), Google DeepMind

## Built while learning

My own projects, each mapped to a stage of the [learning path](learning-path.md). Status is honest: numbers land when they're measured.

| Project | Question | Status |
|---|---|---|
| [llm-serving-bench](https://github.com/Shridhar2104/llm-serving-bench) | What does a 7B model actually cost to serve, and can KV-cache arithmetic predict capacity before you rent a GPU? | Harness built · results pending |
| [quant-bakeoff](https://github.com/Shridhar2104/quant-bakeoff) | FP16 vs FP8 vs AWQ on one GPU: what does each buy in throughput and memory, and what does it cost in accuracy? | Design |
| [paged-attn-triton](https://github.com/Shridhar2104/paged-attn-triton) | Write the paged-KV decode kernel that vLLM and SGLang rely on, validate it, and profile achieved HBM bandwidth. | Design |
| [vllm-k8s-platform](https://github.com/Shridhar2104/vllm-k8s-platform) | Does queue-depth autoscaling beat fixed replicas, and what do cold starts and gateway timeouts really cost? | Design |

---

_Last updated: 12 Dec 2026. Corrections and PRs welcome._ Content licensed [CC BY 4.0](LICENSE).

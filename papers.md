# Papers

[Map](README.md) · [Learning path](learning-path.md) · [Engines & tools](engines.md) · [Papers](papers.md) · [Learn](learn.md) · [Community](community.md) · [Careers](careers.md)

Grouped by technique. Each group starts with the one-line idea.

## Fundamentals & roofline

_Decode is memory-bandwidth-bound, prefill is compute-bound. Everything else follows from that._

- [Efficiently Scaling Transformer Inference (2022)](https://arxiv.org/abs/2211.05102) — Latency vs cost under sharding; the analytical foundation.
- [How To Scale Your Model (2025, book)](https://jax-ml.github.io/scaling-book/) — Rooflines, sharding and inference math, done properly.
- [LLM Inference Unveiled: Survey and Roofline Insights (2024)](https://arxiv.org/abs/2402.16363) — Roofline applied to inference techniques.
- [A Survey on Efficient Inference for LLMs (2024)](https://arxiv.org/abs/2404.14294) — Broad taxonomy.

## Attention kernels

_Tile attention to stay in on-chip memory; tune prefill and decode separately._

- [FlashAttention (2022)](https://arxiv.org/abs/2205.14135) — Exact attention without writing the N×N matrix to HBM.
- [FlashAttention-2 (2023)](https://arxiv.org/abs/2307.08691) — Better parallelism, ~2x over FA1.
- [FlashAttention-3 (2024)](https://arxiv.org/abs/2407.08608) — Hopper: async TMA/WGMMA, warp specialization, FP8.
- [Flash-Decoding (2023)](https://crfm.stanford.edu/2023/10/12/flashdecoding.html) — Split KV across blocks so small-batch decode fills the GPU.
- [FlashInfer (2025)](https://arxiv.org/abs/2501.01005) — Customizable attention engine for serving.
- [FlashAttention-4 (2026)](https://arxiv.org/abs/2603.05451) — Algorithm/pipeline co-design for Blackwell.

## KV cache memory

_Allocate KV in small blocks on demand to kill fragmentation and batch more._

- [PagedAttention / vLLM (2023)](https://arxiv.org/abs/2309.06180) — OS-style paging of the KV cache.
- [vAttention (2024)](https://arxiv.org/abs/2405.04437) — Contiguous virtual KV via CUDA virtual memory.

## Prefix caching & KV reuse

_Reuse KV for shared prefixes and documents across requests._

- [SGLang / RadixAttention (2023)](https://arxiv.org/abs/2312.07104) — Radix-tree prefix cache with LRU eviction.
- [Prompt Cache (2023)](https://arxiv.org/abs/2311.04934) — Modular reuse of attention states.
- [CacheGen (2023)](https://arxiv.org/abs/2310.07240) — Compress and stream KV over the network.
- [CacheBlend (2024)](https://arxiv.org/abs/2405.16444) — Reuse KV for non-prefix RAG chunks.
- [LMCache (2025)](https://arxiv.org/abs/2510.09665) — KV cache layer for vLLM and SGLang.

## Batching & scheduling

_Schedule per iteration; chunk prefills so decodes never stall._

- [Orca (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/yu) — Iteration-level scheduling = continuous batching.
- [SARATHI (2023)](https://arxiv.org/abs/2308.16369) — Chunked prefill with piggybacked decodes.
- [Sarathi-Serve (2024)](https://arxiv.org/abs/2403.02310) — Stall-free throughput/latency trade-off.
- [FastServe (2023)](https://arxiv.org/abs/2305.05920) — Preemptive scheduling to cut completion time.
- [NanoFlow (2024)](https://arxiv.org/abs/2408.12757) — Overlap compute, memory and network within a device.

## Disaggregated prefill/decode

_Run prefill and decode on separate pools; move the KV between them._

- [DistServe (2024)](https://arxiv.org/abs/2401.09670) — Goodput-optimized P/D split.
- [Splitwise (2023)](https://arxiv.org/abs/2311.18677) — Phase splitting across mixed hardware.
- [Mooncake (2024)](https://arxiv.org/abs/2407.00079) — Kimi's KV-centric production architecture.
- [DéjàVu (2024)](https://arxiv.org/abs/2403.01876) — KV streaming for disaggregation and fault tolerance.

## Speculative decoding

_A cheap drafter proposes tokens; the big model verifies them in one pass, losslessly._

- [Speculative Decoding, Leviathan et al. (2022)](https://arxiv.org/abs/2211.17192) — The original lossless algorithm.
- [Speculative Sampling, Chen et al. (2023)](https://arxiv.org/abs/2302.01318) — DeepMind's concurrent version.
- [SpecInfer (2023)](https://arxiv.org/abs/2305.09781) — Tree-based speculation and verification.
- [Medusa (2024)](https://arxiv.org/abs/2401.10774) — Extra decoding heads instead of a draft model.
- [EAGLE-3 (2025)](https://arxiv.org/abs/2503.01840) — Current standard drafter in vLLM and SGLang (see also EAGLE, EAGLE-2).
- [Lookahead Decoding (2024)](https://arxiv.org/abs/2402.02057) — Draft-free Jacobi decoding.

## Quantization

_Fewer bits for weights, activations and KV means less memory traffic and more throughput._

- [LLM.int8() (2022)](https://arxiv.org/abs/2208.07339) — 8-bit matmul with outlier handling.
- [GPTQ (2022)](https://arxiv.org/abs/2210.17323) — One-shot 3-4 bit weight quantization.
- [SmoothQuant (2022)](https://arxiv.org/abs/2211.10438) — W8A8 by migrating activation outliers.
- [AWQ (2023)](https://arxiv.org/abs/2306.00978) — Activation-aware W4; widely deployed.
- [FP8 Formats for Deep Learning (2022)](https://arxiv.org/abs/2209.05433) — Defines E4M3/E5M2.
- [KIVI (2024)](https://arxiv.org/abs/2402.02750) — 2-bit KV cache quantization.
- [QServe (2024)](https://arxiv.org/abs/2405.04532) — W4A8KV4 system co-design.

## KV compression & eviction

_Keep only the KV that matters to bound memory._

- [H2O (2023)](https://arxiv.org/abs/2306.14048) — Heavy-hitter eviction.
- [StreamingLLM / Attention Sinks (2023)](https://arxiv.org/abs/2309.17453) — Sink tokens + sliding window.
- [SnapKV (2024)](https://arxiv.org/abs/2404.14469) — Compress prompt KV by observed attention.

## MoE & expert parallelism

_Shard experts across GPUs; the hard parts are load balance and all-to-all overlap._

- [DeepSeek-V3 Technical Report (2024)](https://arxiv.org/abs/2412.19437) — Deployment section: P/D-specific EP, redundant experts, MTP.
- [DeepSeek V3/R1 inference system overview (2025)](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md) — How a frontier lab actually serves MoE.
- [MegaBlocks (2022)](https://arxiv.org/abs/2211.15841) — Block-sparse dropless MoE kernels.
- [MegaScale-Infer (2025)](https://arxiv.org/abs/2504.02263) — Disaggregated attention and experts.

## Long context & parallelism

_Split sequences and layers across devices when one GPU isn't enough._

- [Megatron-LM (2019)](https://arxiv.org/abs/1909.08053) — Tensor parallelism, still the standard layout.
- [Ring Attention (2023)](https://arxiv.org/abs/2310.01889) — Blockwise attention around a device ring.
- [DeepSpeed Ulysses (2023)](https://arxiv.org/abs/2309.14509) — Sequence parallelism via all-to-all.
- [Context Parallelism for Million-Token Inference (2024)](https://arxiv.org/abs/2411.01783) — Meta's CP for prefill.
- [Helix Parallelism (2025)](https://arxiv.org/abs/2507.07120) — NVIDIA sharding for multi-million-token decode.

## Multi-LoRA & structured output

_Serve many adapters on one base; guarantee valid JSON cheaply._

- [S-LoRA (2023)](https://arxiv.org/abs/2311.03285) — Thousands of concurrent adapters.
- [Punica (2023)](https://arxiv.org/abs/2310.18547) — SGMV kernel for mixed-LoRA batches.
- [Outlines (2023)](https://arxiv.org/abs/2307.09702) — Regex/CFG to FSM-indexed vocabulary.
- [XGrammar (2024)](https://arxiv.org/abs/2411.15100) — Near-zero-overhead grammar engine; default in vLLM and SGLang.

## Frontier (2025-2026)

_Where architectures and serving are heading._

- [DeepSeek-V2 / MLA (2024)](https://arxiv.org/abs/2405.04434) — Latent KV compression.
- [Native Sparse Attention (2025)](https://arxiv.org/abs/2502.11089) — Hardware-aligned trainable sparse attention.
- [DeepSeek-V3.2 / DSA (2025)](https://arxiv.org/abs/2512.02556) — Lightning-indexer sparse attention for cheap long context.
- [Insights into DeepSeek-V3: Hardware Reflections (2025)](https://arxiv.org/abs/2505.09343) — Co-design lessons: MLA, FP8, EP networking.
- [Hardware-Efficient Attention for Fast Decoding (2025)](https://arxiv.org/abs/2505.21487) — High-arithmetic-intensity attention variants.
- [Kimi Linear (2025)](https://arxiv.org/abs/2510.26692) — Hybrid linear attention shrinks KV.
- [Scaling Test-Time Compute Optimally (2024)](https://arxiv.org/abs/2408.03314) — Why reasoning models change serving.
- [HiSparse (2026, preprint)](https://arxiv.org/abs/2608.07009) — Hierarchical HBM/host KV for sparse-attention decode; merged into SGLang.

Preprints from 2026 are not yet peer-reviewed.

_Last updated: 12 Dec 2026. Corrections and PRs welcome._

# Learning path

[Map](README.md) · [Learning path](learning-path.md) · [Engines & tools](engines.md) · [Papers](papers.md) · [Learn](learn.md) · [Community](community.md) · [Careers](careers.md)

Seven stages. Each has the ideas, what to read, and one thing to build so the knowledge sticks. Build in public as you go.

## 1. Foundations

Rooflines, prefill vs decode, KV cache math, why decode is memory-bound.

**Read:** Making Deep Learning Go Brrrr · Transformer Inference Arithmetic · How to Scale Your Model: inference chapter

**Build:** Write a KV-cache capacity calculator and check it against a real GPU.

## 2. Engine internals

PagedAttention, continuous batching, chunked prefill, prefix caching.

**Read:** vLLM paper · Orca · Sarathi-Serve · SGLang paper · Inside vLLM

**Build:** Read nano-vllm end to end; then mini-sglang.

## 3. Measure honestly

TTFT, TPOT, p95/p99, goodput, cost per 1M tokens.

**Read:** Modal LLM Almanac · InferenceX methodology · Artificial Analysis

**Build:** Benchmark one model across concurrency 1/10/50 and publish the table. → my version: [llm-serving-bench](https://github.com/Shridhar2104/llm-serving-bench) (harness built · results pending)

## 4. Make it cheaper

Quantization (FP8, AWQ, GPTQ, NVFP4) and speculative decoding (EAGLE-3).

**Read:** AWQ · SmoothQuant · EAGLE-3 · Medusa

**Build:** FP16 vs FP8 vs AWQ on one GPU, with an accuracy delta. → my version: [quant-bakeoff](https://github.com/Shridhar2104/quant-bakeoff) (design)

## 5. Kernels

GPU memory hierarchy, Triton, CUDA, profiling with Nsight.

**Read:** GPU/Triton Puzzles · Simon Boehm matmul worklog · FlashAttention 1-3 · Flash-Decoding

**Build:** A paged-KV decode kernel in Triton, validated against SDPA. → my version: [paged-attn-triton](https://github.com/Shridhar2104/paged-attn-triton) (design)

## 6. Scale it out

TP/EP, disaggregated prefill/decode, KV-aware routing, autoscaling.

**Read:** DistServe · Mooncake · DeepSeek inference overview · Dynamo & llm-d docs

**Build:** vLLM on Kubernetes with queue-depth autoscaling and a dashboard. → my version: [vllm-k8s-platform](https://github.com/Shridhar2104/vllm-k8s-platform) (design)

## 7. Frontier

MLA, sparse attention, FP4, long context, agent workloads.

**Read:** DeepSeek-V3.2 DSA · FlashAttention-4 · HiSparse · Kimi Linear

**Build:** Contribute a non-trivial PR to vLLM or SGLang.

_Last updated: 12 Dec 2026. Corrections and PRs welcome._

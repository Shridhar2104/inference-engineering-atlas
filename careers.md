# Careers

[Map](README.md) · [Learning path](learning-path.md) · [Engines & tools](engines.md) · [Papers](papers.md) · [Learn](learn.md) · [Community](community.md) · [Careers](careers.md)

## Common titles (2026)
Inference Engineer · Software Engineer, Inference (Performance / Platform / Runtime) · Performance Engineer, Kernels · Member of Technical Staff, Inference · Forward Deployed Engineer, Inference · GPU Performance Engineer

## Skills that show up again and again
- Prefill vs decode, and why decode is memory-bandwidth-bound
- Continuous batching, PagedAttention, KV cache management, prefix sharing
- Source-level knowledge of vLLM, SGLang or TensorRT-LLM (increasingly Dynamo or llm-d)
- Disaggregated serving and MoE expert parallelism
- Quantization (FP8, FP4, INT4) with quality checks
- Speculative decoding, including training your own drafter
- CUDA or Triton, plus Nsight profiling and roofline / speed-of-light models
- Benchmarking at an SLO with latency percentiles and cost per 1M tokens
- Python plus C++ or Rust; Kubernetes and autoscaling

## Sample postings (live as of Dec 2026)
- [Baseten: SWE, Inference Performance](https://jobs.ashbyhq.com/baseten/7cb19a05-8e5b-44cf-b3e7-19949e2eff04) — TRT-LLM, quantization, spec decoding, upstream vLLM/SGLang work.
- [Modal: MTS, Research (Inference)](https://jobs.ashbyhq.com/modal/73c97bbc-8e27-4c5d-b38b-90b3afdb0d93) — Speculators, P/D disaggregation, FP8/INT4, KV management.
- [Together AI: FDE, Strategic Inference](https://job-boards.greenhouse.io/togetherai/jobs/5131941007) — Engine selection and tuning to hit SLOs.
- [Fireworks AI: MTS, Performance Optimization](https://jobs.ashbyhq.com/fireworks/7ad6d17e-950e-4413-be33-9c1489f069d8) — CUDA/ROCm, Nsight, multi-GPU debugging.
- [Anthropic: Performance Engineer, Inference Systems](https://job-boards.greenhouse.io/anthropic/jobs/5224564008) — Profiling, rooflines, tail latency, numerics across GPU/TPU/Trainium.
- [NVIDIA: Senior SWE, AI Inference Performance](https://jobs.nvidia.com/careers/job/893397360291) — TTFT/ITL/P99, speed-of-light models, CUDA Graphs.
- [Sarvam AI (Bengaluru): Performance Engineer, Inference](https://jobs.ashbyhq.com/sarvam/7d2faba2-21a1-4a8a-aff5-f708a6959195) — SGLang/vLLM source fluency, disaggregation, 100B+ MoE serving.

## Who hires
Managed inference (Baseten, Together, Fireworks, Modal, Groq, Cerebras, DeepInfra, OpenRouter), engine companies (Inferact for vLLM, RadixArk for SGLang), labs (Anthropic, OpenAI, Google, Meta), chip teams (NVIDIA, AMD, AWS Neuron), neoclouds (CoreWeave, Nebius, Lambda), and in India: Sarvam AI and a growing set of Bengaluru startups.

## What gets you noticed
One deep, reproducible project with real numbers beats ten tutorials. Hiring managers ask for "concrete outcomes: throughput wins, p99 reductions" and upstream PRs "on non-trivial code paths" (Sarvam's posting says this almost word for word).

_Last updated: 12 Dec 2026. Corrections and PRs welcome._

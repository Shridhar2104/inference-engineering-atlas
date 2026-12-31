# Engines & tools

[Map](README.md) · [Learning path](learning-path.md) · [Engines & tools](engines.md) · [Papers](papers.md) · [Learn](learn.md) · [Community](community.md) · [Careers](careers.md)

## Serving engines & runtimes
- [vLLM](https://github.com/vllm-project/vllm) — Default open-source high-throughput server. PagedAttention, V1 engine, automatic prefix caching. v0.34 (Nov 2026).
- [SGLang](https://github.com/sgl-project/sglang) — RadixAttention prefix caching; strong for agents, structured output, multimodal. v1.0 shipped 4 Dec 2026.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) — NVIDIA's peak-performance engine on NVIDIA GPUs. NVFP4 KV cache in v1.3.
- [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) — Distributed orchestration over vLLM/SGLang/TRT-LLM: disaggregated prefill/decode, KV-aware routing, NIXL transfers.
- [llm-d](https://github.com/llm-d/llm-d) — Kubernetes-native distributed inference (Google, Red Hat, IBM; CNCF Sandbox). 1.0 on 20 Oct 2026.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — GGUF runtime for CPU, GPU and Apple Metal. The local-inference backbone.
- [Ollama](https://github.com/ollama/ollama) — Developer-friendly local runner and API on top of llama.cpp.
- [LMDeploy](https://github.com/InternLM/lmdeploy) — InternLM's TurboMind engine; strong mixed-precision and MXFP4 support.
- [ExLlamaV3](https://github.com/turboderp-org/exllamav3) — Best quality-per-bit on a single consumer GPU (EXL3, QTIP-based).
- [MLX / mlx-lm](https://github.com/ml-explore/mlx-lm) — Apple-silicon inference and fine-tuning.
- [MLC-LLM](https://github.com/mlc-ai/mlc-llm) — Compiler-based (TVM) deployment to browser, mobile and edge.
- [ONNX Runtime GenAI](https://github.com/microsoft/onnxruntime-genai) — Microsoft's generate() loop for Windows, DirectML, CUDA and CPU.
- [KTransformers](https://github.com/kvcache-ai/ktransformers) — CPU/GPU hybrid inference for huge MoE models on modest hardware.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) — Fast inference engine written in Rust.
- [Basalt (new, 2026)](https://github.com/jesdga95/basalt) — Local engine tuned for Blackwell consumer/workstation GPUs: NVFP4, DFlash 2 speculative drafting, MoE experts in system RAM.
- [InferGround (new, 2026)](https://github.com/InferGround/inferground) — Rust and CUDA engine for a single 8x NVIDIA B200 node: each build targets one model on one hardware profile (GLM-5.3, DeepSeek-V4-Pro, DeepSeek-V4.1-Flash, Hy4 and others). Published benchmarks are the project's own.
- [Triton Inference Server](https://github.com/triton-inference-server/server) — NVIDIA's general multi-framework model server.
- [TGI (maintenance mode)](https://github.com/huggingface/text-generation-inference) — Hugging Face's server; in maintenance mode since ~Dec 2025. HF now points to vLLM/SGLang/llama.cpp/MLX.

## KV cache, routing & orchestration
- [LMCache](https://github.com/LMCache/LMCache) — KV-cache offload and sharing layer for vLLM, SGLang and llm-d.
- [Mooncake](https://github.com/kvcache-ai/Mooncake) — Kimi's KV-cache-centric disaggregated serving: transfer engine + distributed KV store.
- [NIXL](https://github.com/ai-dynamo/nixl) — NVIDIA's low-latency data-transfer library used for KV movement in Dynamo.
- [AIBrix](https://github.com/vllm-project/aibrix) — Control plane for vLLM at scale: routing, autoscaling, LoRA management.
- [KServe](https://github.com/kserve/kserve) — Kubernetes model-serving standard; integrates vLLM/llm-d.

## Kernels, compilers & quantization tooling
- [FlashAttention (FA2/FA3/FA4)](https://github.com/Dao-AILab/flash-attention) — IO-aware exact attention. FA3 for Hopper, FA4 for Blackwell (CuTe-DSL, 2026).
- [FlashInfer](https://github.com/flashinfer-ai/flashinfer) — Attention, sampling, MoE and GEMM kernels built for serving; inside vLLM and SGLang.
- [Triton](https://github.com/triton-lang/triton) — Python DSL for writing GPU kernels. The easiest serious entry point.
- [CUTLASS / CuTe / CuTe-DSL](https://github.com/NVIDIA/cutlass) — NVIDIA GEMM templates and Python DSL; powers FA4.
- [ThunderKittens](https://github.com/HazyResearch/ThunderKittens) — Tile primitives for fast kernels; 2.0 adds Blackwell, MXFP8, NVFP4.
- [TileLang](https://github.com/tile-ai/tilelang) — Tile-level kernel DSL.
- [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) — DeepSeek's FP8/FP4 GEMMs and fused MoE kernels.
- [FlashMLA](https://github.com/deepseek-ai/FlashMLA) — DeepSeek's Multi-head Latent Attention decode kernels.
- [DeepEP](https://github.com/deepseek-ai/DeepEP) — Expert-parallel all-to-all communication for MoE.
- [Marlin](https://github.com/IST-DASLab/marlin) — INT4 x FP16 mixed-precision GEMM used in vLLM.
- [torchao](https://github.com/pytorch/ao) — PyTorch-native quantization and sparsity.
- [llm-compressor](https://github.com/vllm-project/llm-compressor) — Quantize models (FP8, INT4, NVFP4) for vLLM.
- [NVIDIA Model Optimizer](https://github.com/NVIDIA/TensorRT-Model-Optimizer) — NVFP4/FP8 quantization toolkit.
- [AITER](https://github.com/ROCm/aiter) — AMD ROCm operator library for inference.

## Hardware
- [NVIDIA Blackwell (B200/B300, GB300 NVL72)](https://www.nvidia.com/en-us/data-center/gb300-nvl72/) — The 2025-26 workhorse; NVFP4 and rack-scale NVLink.
- [NVIDIA Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) — In production late 2026; HBM4, first MLPerf results in v6.1.
- [AMD Instinct MI355X / MI455X](https://www.amd.com/en/products/accelerators/instinct/mi400.html) — HBM-heavy alternative; vLLM/SGLang run on ROCm.
- [Google TPU (Ironwood, TPU 8i)](https://cloud.google.com/tpu) — TPU 8i is serving-focused; vLLM and SGLang run on TPU since Oct 2026.
- [AWS Trainium3 / Inferentia](https://aws.amazon.com/ec2/instance-types/trn3/) — AWS silicon for training and serving.
- [Groq](https://groq.com) — LPU-based inference cloud; NVIDIA licensed its tech in Dec 2025.
- [Cerebras](https://www.cerebras.ai) — Wafer-scale decode; disaggregated GPU-prefill + WSE-decode (Nov 2026).

## Benchmarks & leaderboards
- [MLPerf Inference](https://mlcommons.org/benchmarks/inference) — Industry-standard benchmark. v6.1 (Sep 2026) added agentic tests.
- [SemiAnalysis InferenceX](https://inferencex.semianalysis.com) — Continuous open benchmarks across NVIDIA, AMD, TPU, Trainium; includes AgentX long-context.
- [Artificial Analysis](https://artificialanalysis.ai/leaderboards/providers) — Provider speed, latency and price leaderboards.
- [Modal LLM Engineer's Almanac](https://modal.com/llm-almanac) — Engine benchmarks with methodology.

Versions and dates as of Dec 2026. Vendor speedup claims are the vendor's numbers.

_Last updated: 12 Dec 2026. Corrections and PRs welcome._

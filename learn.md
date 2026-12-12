# Learn

[Map](README.md) · [Learning path](learning-path.md) · [Engines & tools](engines.md) · [Papers](papers.md) · [Learn](learn.md) · [Community](community.md) · [Careers](careers.md)

## Books & long-form guides
- [Inference Engineering (Philip Kiely, Baseten, 2026)](https://www.baseten.co/inference-engineering/) — The first book on the job itself. Free online.
- [How to Scale Your Model (Google DeepMind)](https://jax-ml.github.io/scaling-book/) — Read the roofline and inference chapters first.
- [ML Engineering (Stas Bekman)](https://github.com/stas00/ml-engineering) — Open book on hardware, networking, debugging; has an inference section.
- [Making Deep Learning Go Brrrr (Horace He)](https://horace.io/brrr_intro.html) — Compute- vs memory- vs overhead-bound, from first principles.
- [Transformer Inference Arithmetic (kipply)](https://kipp.ly/transformer-inference-arithmetic/) — Back-of-envelope KV, FLOPs and latency math.
- [Inside vLLM (Aleksa Gordić)](https://www.aleksagordic.com/blog/vllm) — Code-level walkthrough of the V1 engine.
- [Programming Massively Parallel Processors, 4th ed.](https://shop.elsevier.com/books/programming-massively-parallel-processors/hwu/978-0-323-91231-0) — The CUDA textbook.
- [How to Optimize a CUDA Matmul Kernel (Simon Boehm)](https://siboehm.com/articles/22/CUDA-MMM) — The worklog format everyone copies.
- [Large Transformer Model Inference Optimization (Lilian Weng)](https://lilianweng.github.io/posts/2023-01-10-inference-optimization/) — Survey of the classic techniques.
- [Baseten: A guide to LLM inference and performance](https://www.baseten.co/blog/llm-transformer-inference-guide/) — Arithmetic intensity vs ops:byte.
- [Anyscale: Continuous batching](https://www.anyscale.com/blog/continuous-batching-llm-inference) — The classic explainer.
- [Modal GPU Glossary](https://modal.com/gpu-glossary) — GPU concepts, clearly explained.

## Courses & lectures
- [GPU MODE lectures](https://www.youtube.com/@GPUMODE) — 125+ lectures; code at github.com/gpu-mode/lectures.
- [CMU 11-868 LLM Systems](https://llmsystem.github.io/llmsystem2026fall/) — Full LLM systems course (Fall 2026).
- [CMU 15-442/642 ML Systems](https://mlsyscourse.org/) — ML systems course.
- [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/) — GPUs, kernels, Triton, parallelism, inference.
- [MIT 6.5940 Efficient AI (Song Han)](https://hanlab.mit.edu/courses/2026-fall-65940) — Quantization, pruning, efficient serving.
- [CMU 10-414 Deep Learning Systems](https://dlsyscourse.org/) — Build a DL framework (needle).

## Build-it-from-scratch
- [nano-vllm](https://github.com/GeeeekExplorer/nano-vllm) — ~1,200 lines of Python; prefix cache, TP, CUDA graphs. Read it end to end.
- [mini-sglang](https://github.com/sgl-project/mini-sglang) — Official ~5k-line SGLang: radix cache, chunked prefill, overlap scheduling.
- [gpt-fast](https://github.com/meta-pytorch/gpt-fast) — <1,000 lines of PyTorch: compile, int4/int8, speculative decoding.
- [yalm + "Fast LLM Inference From Scratch"](https://andrewkchan.dev/posts/yalm.html) — C++/CUDA engine built step by step (344 points on HN).
- [llm.c / nanochat](https://github.com/karpathy/nanochat) — Karpathy's minimal end-to-end stacks.
- [flash-attention-minimal](https://github.com/tspeterkim/flash-attention-minimal) — FlashAttention in ~100 lines of CUDA.
- [GPU Puzzles](https://github.com/srush/GPU-Puzzles) — Learn CUDA by puzzles.
- [Triton Puzzles](https://github.com/srush/Triton-Puzzles) — Learn Triton by puzzles.
- [LeetGPU](https://leetgpu.com/) — 50+ kernel challenges on real GPUs.
- [GPU MODE leaderboards](https://www.gpumode.com/) — Public, verifiable kernel competitions.

## Blogs, newsletters & podcasts
- [vLLM blog](https://blog.vllm.ai/)
- [LMSYS / SGLang blog](https://lmsys.org/blog/)
- [SemiAnalysis](https://newsletter.semianalysis.com/) — Inference economics and hardware.
- [Thonk From First Principles (Horace He)](https://www.thonking.ai/)
- [Tri Dao's blog](https://tridao.me/blog/)
- [Hazy Research blog](https://hazyresearch.stanford.edu/blog)
- [PyTorch blog](https://pytorch.org/blog/)
- [NVIDIA technical blog](https://developer.nvidia.com/blog/)
- [Chips and Cheese](https://chipsandcheese.com/) — Microarchitecture deep dives.
- [Latent Space](https://www.latent.space/podcast) — Podcast + newsletter.
- [Engineering blogs: Baseten · Together · Fireworks · Modal](https://www.baseten.co/blog/)

_Last updated: 12 Dec 2026. Corrections and PRs welcome._

---
tags: [release]
description: Tau.rs v0.1.1 release announcement.
author: Long Fei
---

# Tau.rs v0.1.1: optimized release

*[Version 0.1.1 — optimized release](https://github.com/taurs-ai/tau.rs/tree/v0.1.1)*

We are releasing `Tau.rs v0.1.1`, an optimized version that delivers competitive
performance in dense and MoE model inference. In our benchmarks, `Tau.rs` outperformed
`vLLM` by a steady margin across `Qwen3.8-27B` (dense) and `Qwen3.6-35B-A3B` (MoE)
on the most recent GPU architectures (B300/Blackwell and H200/Hopper). `SGLang` still
leads in performance.

![Serving Qwen3.6-35B-A3B MoE on B300](v0_1_1_Qwen3_6_35B_A3B_MoE_B300.png)
![Serving Qwen3.6-35B-A3B MoE on H200](v0_1_1_Qwen3_6_35B_A3B_MoE_H200.png)
![Serving Qwen3.8-27B dense on B300](v0_1_1_Qwen3_8_27B_dense_B300.png)
![Serving Qwen3.8-27B dense on H200](v0_1_1_Qwen3_8_27B_dense_H200.png)

[`Tau.rs 0.1.1`, `SGLang 0.5.22`, `vLLM 0.32.0`]

[using `vllm bench serve` with short context (128 tokens) and long context (1024 tokens).]

## 1. Optimizations

This release focuses on closing performance gaps with the two most widely deployed
mainstream inference engines (`SGLang` and `vLLM`) for single-GPU inference (we
will support tensor parallelism in future releases). This is a brute-force
comparison of each inference engine's raw token throughput and latencies on
the same hardware and the same models.

`v0.1.1` includes several categories of optimizations, in addition to the
basic optimizations in `v0.1.0` (like KV-cache, CUDA kernels, and memory reuse):
* Algorithmic optimizations: we implemented vectorized or parallel algorithms for
critical operations like matrix multiplication and `argmax` in critical steps
in GDN recurrence and attention.
* Optimized kernels: we developed more optimized kernels, fused kernels
on the critical paths, and adopted several NVIDIA-optimized kernels released
under the `FlashInfer` project.
* Memory I/O optimization: we eliminated most unnecessary copies, used
direct memory layout for all data transfers on the critical paths, and improved
register sharing between kernels.
* Improved concurrency: for heavyweight matrix operations on the critical
paths, we use multiple streams and warps (thread groups) to allow parallel and
overlapping operations while avoiding register spills.

## 2. Enhanced numerical consistency

Numerical drift happens when a floating-point number is computed and stored using
a finite number of bits (e.g., 32 bits for `fp32` or 16 bits for `bf16`). Numerical
drift is magnified by downcasting (e.g., rounding `fp32` to `bf16`) or upcasting
(e.g., widening `bf16` to `fp32`). Such drift accumulates and grows
layer after layer and eventually leads to different outcomes.

`Tau.rs v0.1.1` enforces a consistent numerical design to minimize numerical
drift. `Tau.rs` uses `fp32` for all internal computation and for passing data. It
downcasts to `bf16` only when it stores data. We believe this is a more consistent
numerical design than what we observed in the other two inference engines
(somewhat ad hoc precision management).

We also did comprehensive layer-by-layer and whole-model input / output alignment
checking against `SGLang`. `Tau.rs` and `SGLang` differed on 2.84% of all compared
pairs, a rate similar to the percentage of differences between `SGLang`
and `vLLM`. Each numerical difference is fully traced, attributed, and analyzed.
A difference is accepted only if it's due to `Tau.rs` having better numerical precision.

---
tags: [release]
description: Tau.rs v0.1.1 release announcement.
author: Long Fei
---

# Tau.rs v0.1.1: optimized release

*Version 0.1.1 — optimized release*

We are relaesing `Tau.rs v0.1.1`, an optimized version that delivers competitive
performance in dense and MoE model inference. In our benchmarks, `Tau.rs` outperformed
`vLLM` by a steady margin across `Qwen3.8-27B` (dense) and `Qwen3.6-35B-A3B` (MoE)
on the most recent GPU architectures (B300/Blackwell and H200/Hopper), and trails
`SGLang`.

![Serving Qwen3.6-35B-A3B MoE on B300](v0_1_1_Qwen3_6_35B_A3B_MoE_B300.png)
![Serving Qwen3.6-35B-A3B MoE on H200](v0_1_1_Qwen3_6_35B_A3B_MoE_H200.png)
![Serving Qwen3.8-27B dense on B300](v0_1_1_Qwen3_8_27B_dense_B300.png)
![Serving Qwen3.8-27B dense on H200](v0_1_1_Qwen3_8_27B_dense_H200.png)

## 1. Optimizations

This release focuses on closing performance gaps with 2 most widely-deployed
mainstream inference engines (`SGLang` and `vLLM`) on single-GPU inference (we
will support tensor parallelism in future releases). This is a brute-force
comparison of each inference engine's raw token throughput and latencies on
the same hardware and the same models.

`v0.1.1` includes several categories of optimizations, in addition to the
basic optimizations in `v0.1.0` (like KV-cache, cuda kernels, and memory reuse):
* Algorithmic optimizations: we implemented vectorized or parallel algorithms on
critical operations like matrix multiplication, `argmax`, etc. in critical steps
in GDN recurrence and attention;
* Optimized kernels: we developed more optimized kernels, fused kernels
on the critical paths, and adopted several NVidia-optimized kernels released 
under the `FlashInfer` project;
* Memory I/O optimization: we eliminated most unnecessary copies, used
direct memory layout for all data transfers on the critical paths, and improved
register sharing between kernels;
* Improved concurrency: for heavy-weight matrix operations on the critical
paths, we use multiple streams and warps (thread groups) to allow parallel and
overlapping operations while avoiding register spills.

## 2. Enhanced numerical consistency

Numerical drifts happen when a floating point number is computed and stored on
a finite number of bits (e.g. 32-bit for `fp32`, or 16-bit for `bf16`). Numerical
drifts are magnified in downcasting (e.g. rounding `fp32` to `bf16`) or upcasting
(e.g. widening `bf16` to `fp32`). Such drifts accumulate and grow
layer-after-layer and eventually lead to different outcomes.

`Tau.rs v0.1.1` enforces a consistent numerical design to minimize numerical
drifts - `Tau.rs` uses `fp32` for all internal computation and passing data, and
only downcast to `bf16` when it stores. We believe this is a more consistent
numerical design than what we observed in the other two inference engines
(somewhat ad hoc precision management).

We also did comprehensive layer-by-layer and whole-model input / output alignment
checking against `SGLang`. `Tau.rs` and `SGLang` differed on 2.84% of all compared
pairs compared, similar to the percentage of differences between `SGLang`
and `vLLM`. Each numerical difference is fully traced, attributed, analyzed, and only
accepted if it's due to `Tau.rs` having better numerical precision.

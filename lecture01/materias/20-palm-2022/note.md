# PaLM (Chowdhery, 2022)
> A 540B-parameter dense decoder trained on Google's Pathways system, showing that scale plus modern architecture choices yields strong few-shot performance.

**Authors / Org:** Chowdhery et al. (Google) | **Year:** 2022 | **Lecture section:** Scaling & the closed era

## Problem
By 2022 it was clear that scaling language models improved capability, but training a single very large dense model efficiently across thousands of accelerators was an open systems and modeling challenge. PaLM asks how far a well-engineered 540B dense model, trained on high-quality data, can push few-shot reasoning, and how to measure hardware efficiency at that scale.

## Key idea / Method
- **Scale:** 540B-parameter dense decoder-only Transformer, trained on 6144 TPU v4 chips via the Pathways orchestration system.
- **Architecture choices** later adopted as defaults: `SwiGLU` FFN (`SwiGLU(x) = (Swish(xW₁) ⊙ xW₂)W₃`), parallel attention + FFN blocks (compute both from the same input), multi-query attention (shared K/V heads for fast decoding), `RoPE` rotary position embeddings, and no bias terms in dense/layernorm layers for stability.
- **MFU metric:** introduced Model FLOPs Utilization, `MFU = achieved throughput / theoretical peak FLOPs`, a hardware-agnostic efficiency measure.

## Results
Strong few-shot results across many NLP, reasoning, and code benchmarks, with notable gains on multi-step reasoning when combined with chain-of-thought prompting. Demonstrated discontinuous "breakthrough" jumps on some tasks with scale.

## Relevance to CS336
Lecture 1 cites PaLM as a defining "closed era" scaling result and as the source of architecture choices students implement in **A1** (Transformer with RoPE, RMSNorm, SwiGLU). Its MFU metric frames the efficiency goals of **A2** (systems/kernels/parallelism), and its scaling behavior motivates **A3** (scaling laws).

## Links
- [Original source](https://arxiv.org/abs/2204.02311)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#scaling)

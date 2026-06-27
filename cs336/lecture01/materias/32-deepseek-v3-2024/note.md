# DeepSeek-V3 (DeepSeek-AI, 2024)
> A 671B-parameter Mixture-of-Experts LLM (37B active per token) trained efficiently with FP8 and released with open weights.

**Authors / Org:** DeepSeek-AI | **Year:** 2024 | **Lecture section:** Open(-ish) models

## Problem
Frontier-quality LLMs are expensive to train and usually closed. DeepSeek-V3 asks how to reach near-frontier performance at a much lower training cost while releasing open weights, using architectural and systems innovations to make large MoE training stable and economical.

## Key idea / Method
- **Mixture-of-Experts (MoE):** ~671B total parameters but only ~37B activated per token, routing each token to a small subset of experts for compute savings.
- **Multi-head Latent Attention (MLA):** compresses keys/values into a low-rank latent to shrink the KV cache, lowering inference memory and cost.
- **Auxiliary-loss-free load balancing:** biases routing to keep experts balanced without a destabilizing auxiliary loss.
- **Multi-token prediction (MTP):** predicts several future tokens per step, densifying the training signal and enabling speculative decoding.
- **FP8 mixed-precision training:** trains the large model in 8-bit floating point for major efficiency gains, with careful numerical handling.

## Results
Performance competitive with leading closed models on reasoning, math, and code benchmarks, achieved at a notably low reported training cost. Released as open weights, making it a reference open(-ish) frontier model.

## Relevance to CS336
Cited in Lecture 1 as a flagship open(-ish) model showing modern frontier-scale design and efficiency. Its components reflect the architectural toolkit students build in A1 (Transformer, RoPE, RMSNorm, SwiGLU); MLA, MoE, and FP8 motivate the efficiency and systems themes explored in A2.

## Links
- [Original source](https://arxiv.org/abs/2412.19437)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

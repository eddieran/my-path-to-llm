# GQA: Grouped-Query Attention (Ainslie, 2023)
> Grouped-query attention uses an intermediate number of KV heads between MHA and MQA, shrinking the KV cache with near-MHA quality.

**Authors / Org:** Ainslie et al. (Google) | **Year:** 2023 | **Lecture section:** Architecture variants

## Problem
Standard multi-head attention (MHA) gives each query head its own key/value heads, so the KV cache that must be loaded at every decoding step is large, and memory bandwidth bottlenecks autoregressive inference. Multi-query attention (MQA) shares a single KV head across all query heads, slashing the cache but degrading quality and destabilizing training. The work seeks the middle ground.

## Key idea / Method
- Partition the `H` query heads into `G` groups; each group shares one key/value head, so there are `G` KV heads with `1 <= G <= H`.
- `G = H` recovers MHA; `G = 1` recovers MQA. Intermediate `G` trades cache size for quality.
- KV cache and memory traffic scale with `G` rather than `H`.
- "Uptraining": convert an existing MHA checkpoint by mean-pooling the KV heads within each group, then fine-tune on a small fraction (~5%) of pretraining compute — no training from scratch.

## Results
GQA matches MHA quality closely while running nearly as fast as MQA, and uptraining recovers most of the gap cheaply. It is now standard in many large models (e.g. Llama 2/3 variants).

## Relevance to CS336
Cited in Lecture 1 as an architecture variant for efficient attention. It informs the Transformer design discussed for the course; the from-scratch Transformer in A1 (BPE tokenizer + RoPE, RMSNorm, SwiGLU + AdamW) provides the attention baseline GQA modifies, and the KV-cache framing motivates inference-efficiency topics.

## Links
- [Original source](https://arxiv.org/abs/2305.13245)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

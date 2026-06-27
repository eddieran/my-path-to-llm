# Mistral 7B (Jiang, 2023)
> A 7B open-weight LLM that uses grouped-query and sliding-window attention to outperform larger models with efficient long-context inference.

**Authors / Org:** Jiang et al. (Mistral AI) | **Year:** 2023 | **Lecture section:** Architecture variants

## Problem
Larger models cost more to serve and run inference slower, especially over long contexts where standard attention scales poorly with sequence length. The question: can a small, dense 7B model match or beat much larger models while staying cheap and fast to run?

## Key idea / Method
- **Grouped-query attention (GQA):** query heads share a smaller set of key/value heads, shrinking the KV cache and speeding decoding with little quality loss (interpolates between multi-head and multi-query attention).
- **Sliding-window attention (SWA):** each token attends only to the previous `W` tokens; stacking layers lets information propagate beyond `W`, giving an effective receptive field of `W × num_layers` at linear cost.
- **Rolling buffer KV cache:** because attention is windowed, the cache is bounded to size `W`, capping memory for long sequences.
- Otherwise a standard decoder Transformer: RoPE, RMSNorm, SwiGLU feed-forward.

## Results
Outperforms Llama 2 13B across the evaluated benchmarks and approaches or beats Llama 1 34B on reasoning, math, and code, while being a 7B model. Released under Apache 2.0 with an instruction-tuned variant.

## Relevance to CS336
Cited as a canonical efficiency-oriented architecture variant. Its core ingredients (RoPE, RMSNorm, SwiGLU) are exactly what students implement in **A1** (Transformer + BPE + AdamW + training loop); GQA and the KV-cache idea connect to the inference/systems themes in **A2**.

## Links
- [Original source](https://arxiv.org/abs/2310.06825)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

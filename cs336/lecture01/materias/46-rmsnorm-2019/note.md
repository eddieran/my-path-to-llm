# RMSNorm (Zhang, 2019)
> A simpler, cheaper alternative to LayerNorm that normalizes activations by their root-mean-square only, dropping mean-centering and bias.

**Authors / Org:** Biao Zhang & Rico Sennrich (Edinburgh / Zurich) | **Year:** 2019 | **Lecture section:** Architecture variants

## Problem
LayerNorm stabilizes training by re-centering and re-scaling activations, but both operations add compute and the mean/variance statistics must be recomputed per token. The authors ask which part actually matters. They hypothesize that re-scaling (variance) provides most of the benefit, while re-centering (mean subtraction) is largely unnecessary overhead.

## Key idea / Method
- Normalize each activation vector by its root mean square, with no mean subtraction and no bias term.
- `RMSNorm(x) = g * x / sqrt(mean(x^2) + eps)`, where `g` is a learned per-dimension gain.
- Because it skips computing the mean, it has fewer operations and less memory traffic than LayerNorm while keeping a similar stabilizing effect.
- A partial variant (`pRMSNorm`) estimates RMS from a subset of dimensions for extra speed.

## Results
Matches or nears LayerNorm quality across machine translation, language modeling, and other tasks, while cutting normalization overhead and yielding faster wall-clock training (reported ~7-64% speedups depending on setup).

## Relevance to CS336
RMSNorm is the normalization used in modern LLMs (LLaMA, etc.), so Lecture 1 cites it as a standard architecture variant. You implement RMSNorm directly in **A1** (BPE tokenizer + Transformer with RoPE, RMSNorm, SwiGLU + AdamW + training loop) as part of building the Transformer block.

## Links
- [Original source](https://arxiv.org/abs/1910.07467)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

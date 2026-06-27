# Hyena Hierarchy (Poli, 2023)
> A subquadratic attention replacement built from long implicit convolutions interleaved with element-wise gating.

**Authors / Org:** Poli et al. (Stanford / Hazy Research, MILA) | **Year:** 2023 | **Lecture section:** Architecture variants

## Problem
Self-attention costs O(n²) in sequence length, capping context windows and making long-sequence modeling expensive. Prior subquadratic operators (sparse/linear attention) often traded away quality. Hyena asks whether a simple convolution-plus-gating recurrence can match attention quality at far lower asymptotic cost.

## Key idea / Method
- Replace attention with a recurrence of long convolutions and data-controlled gating: `y = x · (h * x)`, repeated for several orders.
- Filters `h` are *implicit*: an MLP maps positional encodings to filter values, so filters can be arbitrarily long without a parameter blowing up with length.
- Long convolutions run via FFT in `O(n log n)` instead of `O(n²)`.
- Multiplicative gating injects input dependence (the role attention normally plays), recovering expressivity lost by plain convolution.
- Conceptually a state-space-style sequence mixer, related to S4/H3.

## Results
On language modeling (e.g. The Pile) and associative-recall tasks, Hyena approaches Transformer quality while scaling much better to long sequences, with large wall-clock speedups at long context.

## Relevance to CS336
Lecture 1 lists Hyena under architecture variants as an example of moving *beyond* attention toward subquadratic sequence mixers, motivating why the Transformer's quadratic cost matters. It is background context, not implemented in any assignment; A1 builds a standard attention Transformer (RoPE, RMSNorm, SwiGLU), and Hyena marks the contrast.

## Links
- [Original source](https://arxiv.org/abs/2302.10866)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

# Muon (Jordan, 2024)
> An optimizer for 2D hidden-layer weights that orthogonalizes momentum updates via Newton-Schulz iteration, beating AdamW on speed.

**Authors / Org:** Keller Jordan | **Year:** 2024 | **Lecture section:** Training: optimizers & schedules

## Problem
AdamW updates each weight coordinate independently and ignores matrix structure. For 2D hidden weight matrices, raw momentum updates can be dominated by a few directions, wasting capacity. The question: can exploiting the matrix geometry of gradients yield faster, more efficient training?

## Key idea / Method
- Compute the usual SGD-momentum update `B = momentum buffer of gradients`, then **orthogonalize** it before applying.
- Replace `B` with the nearest semi-orthogonal matrix `U Vᵀ` from its SVD `B = U Σ Vᵀ` — i.e. flatten singular values to 1.
- Approximate this cheaply with a few **Newton-Schulz iterations** (matrix polynomials), avoiding an explicit SVD; runs in bf16 on-GPU.
- Update: `W ← W - lr · NewtonSchulz(B)`.
- Applies only to 2D hidden weights; embeddings, output head, and biases stay on AdamW.

## Results
Muon set NanoGPT speedrun records, reaching target validation loss in noticeably fewer steps/wallclock than well-tuned AdamW, with modest per-step overhead and similar memory.

## Relevance to CS336
Lecture 1 cites Muon as a recent alternative to AdamW in the optimizers-and-schedules survey, illustrating that optimizer choice still moves the frontier. The course's default training stack (A1's Transformer + AdamW loop) uses AdamW, with Muon flagged as state-of-the-art to be aware of.

## Links
- [Original source](https://kellerjordan.github.io/posts/muon/)
- [Local snapshot](./source.html)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#training)

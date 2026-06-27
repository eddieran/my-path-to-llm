# Layer Normalization (Ba, 2016)
> Normalize each token's activations across its own features, removing batch-statistics dependence and stabilizing training.

**Authors / Org:** Ba, Kiros & Hinton (U. Toronto) | **Year:** 2016 | **Lecture section:** Architecture variants

## Problem
Batch Normalization stabilizes deep nets but ties each example's statistics to the rest of the mini-batch, which is awkward for variable-length sequences and RNNs, breaks with tiny batches, and behaves differently at train vs. test time. A normalization scheme that is independent of batch size and consistent across modes was needed.

## Key idea / Method
- Compute mean and variance **across the feature/hidden dimension for each token independently**, not across the batch.
- Normalize, then apply learned per-feature gain and bias: `y = g ⊙ (x − μ)/√(σ² + ε) + b`, with `μ, σ²` over that token's features.
- Same computation at train and test time; no running statistics to track.
- Drop-in per-layer; especially natural for recurrent and Transformer architectures.

## Results
Speeds up and stabilizes convergence on RNNs and feed-forward nets, working well where BatchNorm struggles (recurrence, small/streaming batches). Became the default normalizer in the original Transformer.

## Relevance to CS336
Lecture 1 lists LayerNorm as the baseline norm in the original Transformer. A1 builds a Transformer but uses **RMSNorm** (a simplified, mean-free LayerNorm variant), so understanding LayerNorm motivates that design choice and the pre-norm vs. post-norm placement discussion.

## Links
- [Original source](https://arxiv.org/abs/1607.06450)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

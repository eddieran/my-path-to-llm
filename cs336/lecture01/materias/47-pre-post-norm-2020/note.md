# Pre-LN vs Post-LN Transformer (Xiong, 2020)
> Placing LayerNorm inside the residual branch (Pre-LN) yields well-behaved gradients, removing the need for learning-rate warmup.

**Authors / Org:** Xiong et al. (MSRA) | **Year:** 2020 | **Lecture section:** Architecture variants

## Problem
The original ("Post-LN") Transformer applies LayerNorm after the residual addition, and is notoriously hard to optimize: it requires a carefully tuned learning-rate warmup stage and is sensitive to initialization. Why warmup is essential, and whether it can be avoided, was poorly understood.

## Key idea / Method
- Analyze gradients at initialization via mean-field theory for two LayerNorm placements.
- **Post-LN:** `x_{l+1} = LN(x_l + F(x_l))` — gradients near the output layer are large and scale with depth, so a large initial LR diverges.
- **Pre-LN:** `x_{l+1} = x_l + F(LN(x_l))` — LN sits inside the residual branch, keeping an identity path; expected gradient magnitudes are bounded and roughly depth-independent.
- Consequence: Pre-LN can be trained stably with a large LR and **no warmup**.

## Results
Pre-LN Transformers train stably without warmup, converge faster, are less hyperparameter-sensitive, and reach comparable or better quality on MT and pretraining — while simplifying the optimization recipe.

## Relevance to CS336
Lecture 1 cites it to justify the now-standard Pre-norm design. The A1 Transformer is built Pre-norm (with RMSNorm, RoPE, SwiGLU), so this paper is the rationale behind that architectural choice.

## Links
- [Original source](https://arxiv.org/abs/2002.04745)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

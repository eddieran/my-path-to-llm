# AdamW: Decoupled Weight Decay (Loshchilov, 2017)
> AdamW fixes Adam's broken weight decay by decoupling it from the gradient-based update instead of folding it into the loss as L2.

**Authors / Org:** Loshchilov & Hutter (University of Freiburg) | **Year:** 2017 | **Lecture section:** Training: optimizers & schedules

## Problem
In SGD, L2 regularization and weight decay are equivalent. In adaptive optimizers like Adam they are not: adding L2 to the loss means the penalty gets scaled by Adam's per-parameter adaptive learning rate (the `1/sqrt(v)` term), so large-gradient weights are decayed less. This couples regularization strength to gradient history and hurts generalization.

## Key idea / Method
- Decouple weight decay from the gradient update: apply it as a separate shrinkage step on the weights, not through the gradient/loss.
- Update: `θ ← θ − lr · (m̂/(√v̂ + ε) + λ·θ)`, where the `λ·θ` term sits outside the adaptive normalization.
- Weight decay now acts uniformly on all weights, independent of gradient magnitude.
- Makes learning rate and weight decay more independently tunable; pairs naturally with LR schedules (cosine).

## Results
AdamW restores the regularization behavior expected from weight decay, yielding better generalization than vanilla Adam and closing much of Adam's generalization gap versus SGD with momentum across image and language models. It has become the default optimizer for training Transformers.

## Relevance to CS336
Lecture 1 lists it as the optimizer you implement in A1. In A1 = BPE tokenizer + Transformer (RoPE, RMSNorm, SwiGLU) + AdamW + training loop, you code the AdamW update and combine it with a cosine LR schedule and gradient clipping to train the language model.

## Links
- [Original source](https://arxiv.org/abs/1711.05101)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#training)

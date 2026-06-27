# Adam (Kingma, 2014)
> Adam is a first-order stochastic optimizer combining momentum and RMSProp with bias-corrected adaptive per-parameter learning rates.

**Authors / Org:** Diederik Kingma & Jimmy Ba (Univ. of Amsterdam / Univ. of Toronto) | **Year:** 2014 | **Lecture section:** Neural ingredients (2010s)

## Problem
Training deep nets with plain SGD requires careful, often hand-tuned learning-rate schedules and struggles with noisy, sparse, or ill-scaled gradients. Existing adaptive methods (AdaGrad, RMSProp) addressed parts of this but lacked a unified, robust default. The goal was an optimizer that works well out of the box across many architectures with little tuning.

## Key idea / Method
- Adam = RMSProp + momentum with bias-corrected first/second moment estimates.
- Track exponential moving averages of the gradient (1st moment `m`) and squared gradient (2nd moment `v`): `m_t = β1 m_{t-1} + (1-β1) g_t`, `v_t = β2 v_{t-1} + (1-β2) g_t^2`.
- Correct for zero-initialization bias: `m̂ = m_t/(1-β1^t)`, `v̂ = v_t/(1-β2^t)`.
- Update: `θ_t = θ_{t-1} - α · m̂ / (sqrt(v̂) + ε)`, giving each parameter its own adaptive step.
- Defaults (`β1=0.9, β2=0.999, ε=1e-8`) work broadly; later AdamW decouples weight decay.

## Results
Robust, fast convergence across logistic regression, MLPs, and CNNs, matching or beating SGD/AdaGrad/RMSProp with minimal tuning. Became the de facto optimizer for deep learning.

## Relevance to CS336
Lecture 1 lists Adam among the core 2010s neural ingredients that make modern Transformer training practical. Its decoupled-decay variant AdamW is the optimizer you implement and use in Assignment 1 (A1 = BPE tokenizer + Transformer with RoPE, RMSNorm, SwiGLU + AdamW + training loop), underpinning every later assignment's training runs.

## Links
- [Original source](https://arxiv.org/abs/1412.6980)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

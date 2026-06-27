# WSD / MiniCPM (Hu, 2024)
> A learning-rate schedule with warmup, a long constant phase, and a short rapid decay — enabling flexible, restartable token budgets.

**Authors / Org:** Hu et al. (Tsinghua / ModelBest) | **Year:** 2024 | **Lecture section:** Training: optimizers & schedules

## Problem
Cosine LR schedules require committing to a fixed total token budget up front: the decay is stretched across the whole run, so you cannot cleanly stop early or extend training without retraining. This makes continual training and budget exploration expensive, and obscures how much of the gain comes from the final LR annealing.

## Key idea / Method
- **Warmup-Stable-Decay (WSD)** splits training into three phases:
  - `Warmup`: linearly ramp LR up to a max value.
  - `Stable`: hold LR constant for the bulk of training (the long phase).
  - `Decay`: over a short final window, rapidly anneal LR toward zero.
- The long constant phase means a single checkpoint can serve as a reusable starting point: you decay from it whenever you decide to stop, so the **token budget is flexible** rather than fixed in advance.
- Loss drops sharply during the decay phase, isolating the benefit of annealing.
- Used to train the **MiniCPM** small (≈1–2B) language models, with data-mixture and batch-size studies layered on top.

## Results
MiniCPM models trained with WSD match or beat much larger contemporaries on standard benchmarks. WSD reaches loss comparable to a tuned cosine schedule while allowing cheap continuation and budget choices; the rapid decay yields a distinctive sharp final loss drop.

## Relevance to CS336
Lecture 1 cites WSD as a modern alternative to cosine in the optimizers-and-schedules discussion, motivating why schedule choice matters for compute efficiency and scaling. It frames LR scheduling decisions that resurface when implementing the **A1** training loop (AdamW + schedule) and connect to **A3** scaling-law experiments where flexible token budgets are valuable.

## Links
- [Original source](https://arxiv.org/abs/2404.06395)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#training)

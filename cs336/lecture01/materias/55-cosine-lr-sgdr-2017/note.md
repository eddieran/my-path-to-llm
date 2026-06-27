# Cosine LR Schedule / SGDR (Loshchilov, 2017)
> A learning-rate schedule that smoothly decays via a cosine curve, optionally with periodic "warm restarts," now the default for LLM training.

**Authors / Org:** Ilya Loshchilov & Frank Hutter (University of Freiburg) | **Year:** 2017 | **Lecture section:** Training: optimizers & schedules

## Problem
SGD convergence is sensitive to the learning-rate schedule. Simple step decay is hand-tuned and brittle, and restarting optimization can help escape poor regions and traverse multimodal loss landscapes. The work asks how to anneal the learning rate smoothly and whether periodic restarts improve and accelerate convergence.

## Key idea / Method
- Decay the learning rate over a cycle following a half-cosine curve from a max to a min value.
- `lr = lr_min + 0.5*(lr_max - lr_min)*(1 + cos(pi * t_cur / T_i))`, where `t_cur` is steps since the last restart and `T_i` the cycle length.
- Warm restarts: at the end of a cycle, reset `lr` back to `lr_max` (a "warm restart," not a fresh init), optionally growing `T_i` each cycle.
- Restarts can act as cheap snapshot ensembling.

## Results
On CIFAR-10/100, SGDR matches or beats standard step-decay schedules while converging faster, and the cyclic snapshots ensemble well. The smooth cosine decay proved broadly robust across settings.

## Relevance to CS336
Lecture 1 cites it as the source of the cosine decay used to train most LLMs. In practice LLMs use a single cosine cycle (linear warmup then cosine decay to a small final LR), without restarts. You implement this schedule in the A1 training loop alongside AdamW when training the Transformer.

## Links
- [Original source](https://arxiv.org/abs/1608.03983)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#training)

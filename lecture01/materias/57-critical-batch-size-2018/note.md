# Critical Batch Size (McCandlish, 2018)
> A single statistic, the gradient noise scale, predicts the largest useful batch size for training, setting the limit of data-parallel speedups.

**Authors / Org:** McCandlish, Kaplan, Amodei et al. (OpenAI) | **Year:** 2018 | **Lecture section:** Training: optimizers & schedules

## Problem
Large-batch training lets you trade more parallel compute for fewer optimization steps (less wall-clock time), but only up to a point. Beyond some batch size, doubling the batch barely reduces the steps needed, wasting compute. The paper asks: can we predict, cheaply and a priori, where this point of diminishing returns lies for a given task and model?

## Key idea / Method
- Defines the **gradient noise scale** `B_noise = tr(H Σ) / (Gᵀ H G)`, simplified in practice to the ratio of gradient variance to gradient squared-norm (`B_simple = tr(Σ) / |G|²`).
- It measures the signal-to-noise ratio of the gradient: how much the per-example gradient varies relative to the true gradient.
- The **critical batch size** sits near this noise scale: below it, larger batches cut steps almost linearly; above it, returns sharply diminish.
- Captures a Pareto frontier trading off training steps vs. total examples (compute) processed.

## Results
- A single noise-scale measurement predicts the critical batch size across diverse tasks (supervised vision, language modeling, RL).
- The noise scale grows over training and with harder tasks, so larger/later models tolerate larger batches.
- Explains why RL and large generative models can exploit very large batches.

## Relevance to CS336
Lecture 1 cites it under optimizers and schedules to explain how batch size, learning rate, and parallelism interact: there is a regime where more data-parallel hardware stops buying speed. This framing motivates batch-size choices in the A1 training loop and underpins compute-efficiency reasoning explored further in A3 scaling laws.

## Links
- [Original source](https://arxiv.org/abs/1812.06162)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#training)

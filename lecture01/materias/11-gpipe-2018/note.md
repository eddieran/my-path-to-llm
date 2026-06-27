# GPipe (Huang, 2018)
> Pipeline parallelism with micro-batching that splits a deep network across accelerators to train models too large for a single device.

**Authors / Org:** Huang et al. (Google) | **Year:** 2018 | **Lecture section:** Neural ingredients (2010s)

## Problem
Giant neural networks exceed the memory of a single accelerator, but naive model parallelism (placing consecutive layers on different devices) leaves most devices idle, since each stage waits on the previous one. The challenge is scaling model depth/size efficiently without losing hardware utilization or changing the model.

## Key idea / Method
- **Pipeline parallelism:** partition the layer stack into sequential stages, one per accelerator, so a network larger than any single device's memory can be trained.
- **Micro-batching:** split each mini-batch into smaller micro-batches that flow through the pipeline so multiple stages compute simultaneously, shrinking the idle "bubble."
- **Synchronous gradient accumulation:** gradients from all micro-batches are summed before the optimizer step, so results are numerically identical to non-pipelined training (no quality loss).
- **Re-materialization (activation checkpointing):** recompute activations in the backward pass instead of storing them, cutting peak memory.
- Library-based and model-agnostic: works with any sequential layer architecture.

## Results
Near-linear speedups as more accelerators are added, enabling much larger models (e.g., very deep Transformers and AmoebaNet image models) than fit on one device, with accuracy matching unpartitioned baselines.

## Relevance to CS336
Lecture 1 lists GPipe among 2010s systems ingredients that made large-scale training feasible. Pipeline parallelism and activation re-materialization are core concepts revisited in the systems/parallelism material; assignment A2 (systems/Triton kernels/parallelism) is where these distributed-training ideas are exercised hands-on.

## Links
- [Original source](https://arxiv.org/abs/1811.06965)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

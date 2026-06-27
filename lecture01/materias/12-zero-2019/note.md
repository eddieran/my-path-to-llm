# ZeRO (Rajbhandari, 2019)
> Eliminate memory redundancy in data parallelism by sharding optimizer states, gradients, and parameters across ranks—enabling 100B+ parameter training.

**Authors / Org:** Rajbhandari et al. (Microsoft) | **Year:** 2019 | **Lecture section:** Neural ingredients (2010s)

## Problem
Standard data parallelism replicates the full model, gradients, and optimizer states on every GPU, so memory—not compute—caps model size. Adam alone stores fp32 weights, momentum, and variance, costing ~16 bytes per parameter. Pure model parallelism scales poorly across nodes. The question: how to train far larger models without paying for full per-GPU replication?

## Key idea / Method
- **ZeRO-DP** partitions the three replicated tensors across the N data-parallel ranks instead of copying them:
  - **Stage 1 (Pos):** shard optimizer states → ~4x memory saving.
  - **Stage 2 (Pos+g):** also shard gradients → ~8x saving.
  - **Stage 3 (Pos+g+p):** also shard parameters → memory drops ~linearly with N.
- Each rank owns a `1/N` slice; needed parameters are gathered on-the-fly via all-gather, gradients reduced via reduce-scatter, keeping communication volume comparable to plain data parallelism.
- **ZeRO-R** further cuts activation memory and fragmentation.

## Results
Demonstrated training of models with 100B+ parameters over 400+ GPUs with super-linear throughput, and showed a path toward trillion-parameter scale—far beyond what fits with replicated data parallelism.

## Relevance to CS336
Lecture 1 cites ZeRO as a core systems ingredient enabling large-scale training. It underpins the memory/parallelism material in A2 (systems, Triton kernels, parallelism), explaining how optimizer-state and gradient sharding (the basis of FSDP/DeepSpeed) make modern LLM training feasible.

## Links
- [Original source](https://arxiv.org/abs/1910.02054)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

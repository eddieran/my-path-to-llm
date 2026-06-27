# Megatron-LM (Shoeybi, 2019)
> Tensor (intra-layer) model parallelism that splits Transformer matrix multiplies across GPUs, enabling training of multi-billion-parameter language models.

**Authors / Org:** Shoeybi et al. (NVIDIA) | **Year:** 2019 | **Lecture section:** Neural ingredients (2010s)

## Problem
Transformer language models were growing past the memory of a single GPU, so they no longer fit even one accelerator's RAM. Existing data parallelism replicates the whole model and cannot help. A way to shard a single layer's computation across devices was needed, ideally without rewriting the model or adding a custom compiler.

## Key idea / Method
- **Tensor (intra-layer) model parallelism:** partition the weight matrices of each layer across GPUs so one layer's compute is split, not replicated.
- **MLP block:** split the first GEMM column-wise (`Y = GeLU(X·A)`, `A` sharded by columns), then the second row-wise (`Z = Y·B`), so only one all-reduce is needed in forward and one in backward.
- **Self-attention:** shard across attention heads, keeping each head's computation local to a GPU.
- Implemented with a few `f`/`g` conjugate all-reduce operators in native PyTorch — no custom compiler.
- Composes with data and pipeline parallelism for large-scale training.

## Results
Scaled GPT-2/BERT-style models to billions of parameters with high GPU utilization and strong scaling efficiency across hundreds of GPUs, achieving state-of-the-art results on language modeling and downstream tasks at the time.

## Relevance to CS336
Lecture 1 cites Megatron-LM as a core "neural ingredient" enabling large-model training. Tensor model parallelism is foundational to the systems portion of the course (A2 = systems/Triton kernels/parallelism), where sharding compute across GPUs becomes essential once models exceed single-device memory.

## Links
- [Original source](https://arxiv.org/abs/1909.08053)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

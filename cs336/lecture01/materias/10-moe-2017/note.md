# Sparsely-Gated Mixture-of-Experts (Shazeer, 2017)
> A sparse MoE layer routes each token to a few of thousands of experts, giving huge model capacity at nearly constant per-token compute.

**Authors / Org:** Shazeer et al. / Google Brain | **Year:** 2017 | **Lecture section:** Neural ingredients (2010s)

## Problem
Model quality scales with parameter count, but dense models pay FLOPs for every parameter on every input, making very large networks too expensive to train and serve. The authors ask how to grow capacity by orders of magnitude while keeping per-example computation roughly fixed.

## Key idea / Method
- Insert a **Mixture-of-Experts layer**: a large set of expert sub-networks (e.g. feed-forward nets) plus a trainable **gating network** that selects a small subset per token.
- **Sparse, top-k gating**: only k experts are active per token, so compute stays low even with thousands of experts. Roughly `y = sum_{i in TopK} g_i(x) * Expert_i(x)`.
- **Noisy top-k gating** adds tunable noise for exploration before keeping the top k.
- **Load-balancing loss** discourages the gate from collapsing onto a few experts, keeping utilization even across the expert pool.

## Results
Demonstrated on large-scale language modeling and machine translation, MoE layers (up to billions of parameters) improved quality over dense baselines at comparable or lower computational cost. Established conditional computation as practical at scale.

## Relevance to CS336
Lecture 1 cites it as a core "neural ingredient": the origin of sparse MoE routing that underlies many modern frontier LLMs (efficient capacity scaling). It is not directly implemented in an assignment, but motivates the efficiency and scaling themes covered in A2 (systems/parallelism) and A3 (scaling laws).

## Links
- [Original source](https://arxiv.org/abs/1701.06538)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

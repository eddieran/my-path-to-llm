# Linear Attention / Transformers are RNNs (Katharopoulos, 2020)
> Replacing softmax with a kernel feature map makes attention linear-time and turns autoregressive decoding into an RNN-like recurrence.

**Authors / Org:** Katharopoulos et al. (EPFL) | **Year:** 2020 | **Lecture section:** Architecture variants

## Problem
Standard softmax self-attention computes an `N x N` score matrix, costing `O(N^2)` time and memory in sequence length `N`. This makes long sequences expensive and, for autoregressive generation, forces re-attending over the whole prefix at every step. The paper asks whether attention can be made linear in `N` while preserving expressiveness.

## Key idea / Method
- Write attention generically with a similarity kernel, then approximate it as a dot product of feature maps: `sim(q,k) = phi(q)·phi(k)`.
- This lets you reorder the computation: instead of `softmax(QK^T)V`, compute `phi(Q) (phi(K)^T V)`, so the `K`/`V` summary is shared across queries -> `O(N)` time and memory.
- They use a simple positive feature map `phi(x) = elu(x) + 1` (no softmax normalization needed).
- For causal/autoregressive decoding, the running sums `S = sum phi(k)v^T` and `Z = sum phi(k)` become recurrent state, so each new token updates a fixed-size state — exactly an RNN-style recurrence with `O(1)` per-step cost.

## Results
Comparable quality to softmax Transformers on autoregressive tasks (e.g. image generation, speech) while being dramatically faster and more memory-efficient, with thousands-fold speedups in long-sequence autoregressive inference.

## Relevance to CS336
Cited in Lecture 1 as an "architecture variant" — an efficiency-motivated alternative to full attention and an early entry in the linear/sub-quadratic attention lineage (Performer, RWKV, state-space/Mamba). It frames the recurrence-vs-attention duality that motivates later efficiency work, though the course's assignments use standard softmax attention (A1 builds the Transformer with RoPE/RMSNorm/SwiGLU; A2 covers systems/kernels). It is background reading, not implemented.

## Links
- [Original source](https://arxiv.org/abs/2006.16236)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

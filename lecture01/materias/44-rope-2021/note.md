# RoPE (Su, 2021)
> Encode token positions by rotating query/key vectors, giving Transformers relative-position awareness with good length extrapolation.

**Authors / Org:** Su et al. (Zhuiyi Technology) | **Year:** 2021 | **Lecture section:** Architecture variants

## Problem
Absolute position embeddings (learned or sinusoidal added to inputs) don't naturally express the *relative* distance between tokens, and they generalize poorly to sequences longer than seen in training. The question: can position be injected so that attention scores depend only on relative offsets, while extrapolating to longer contexts?

## Key idea / Method
- Apply a position-dependent rotation directly to query and key vectors before computing attention, rather than adding a position vector to embeddings.
- Each 2D sub-block of the vector is rotated by an angle proportional to position `m` and a frequency `θ_i`; stacking these gives a block-diagonal rotation matrix `R_m` (Eq. 13).
- Rotate: `q_m = R_m q`, `k_n = R_n k`. The dot product then satisfies `⟨R_m q, R_n k⟩ = f(q, k, m−n)` — it depends only on the relative offset `m−n`.
- No added parameters; works with linear attention; different frequencies per dimension act like a multi-scale clock.

## Results
RoFormer matches or beats absolute/relative position baselines on language modeling and long-document tasks, with faster convergence and better behavior on longer sequences. RoPE is now standard in LLaMA, GPT-NeoX, PaLM, and most modern LLMs.

## Relevance to CS336
Cited in Lecture 1 as a core architecture variant. You implement RoPE in **A1** (BPE tokenizer + Transformer with RoPE, RMSNorm, SwiGLU + AdamW + training loop), applying the per-position block-diagonal rotation to Q and K inside attention.

## Links
- [Original source](https://arxiv.org/abs/2104.09864)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

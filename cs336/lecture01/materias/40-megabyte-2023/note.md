# MEGABYTE (Yu, 2023)
> A token-free, multiscale byte-level Transformer that uses patches to model million-byte sequences efficiently.

**Authors / Org:** Yu et al. (Meta AI) | **Year:** 2023 | **Lecture section:** Tokenization

## Problem
Standard Transformers operate on tokens because self-attention scales quadratically with sequence length, making raw byte sequences prohibitively expensive. Yet tokenization adds complexity, language bias, and brittleness. The question: can we model long sequences directly from bytes, avoiding tokenization while staying compute-feasible?

## Key idea / Method
- Segment the byte sequence into fixed-size **patches** (e.g. P bytes each), giving a two-level hierarchy.
- A large **global** Transformer attends across patch representations (one position per patch), capturing long-range structure cheaply.
- A small **local** Transformer autoregressively predicts the bytes *within* each patch.
- This decomposition cuts self-attention cost: global attends over `len/P` positions instead of `len`, so cost drops roughly by a factor of `P`.
- Enables parallel decoding within patches and sub-quadratic scaling to very long (million-byte) inputs.

## Results
Competitive with subword baselines on long-context language modeling and strong on byte-level tasks across modalities (text, image, audio). Shows byte models can scale to long sequences that are intractable for vanilla byte Transformers, narrowing the gap with tokenized models.

## Relevance to CS336
Lecture 1's tokenization section cites MEGABYTE as the leading example of the **token-free / byte-level** alternative to BPE, motivating *why* tokenization exists and its tradeoffs. It contrasts with A1, where you implement a BPE tokenizer plus a Transformer (RoPE, RMSNorm, SwiGLU); MEGABYTE itself is not implemented, but frames the design space.

## Links
- [Original source](https://arxiv.org/abs/2305.07185)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#tokenization)

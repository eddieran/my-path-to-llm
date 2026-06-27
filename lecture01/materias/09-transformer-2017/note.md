# Transformer (Vaswani, 2017)
> Introduces the Transformer: an attention-only encoder-decoder that drops recurrence entirely, enabling parallel training and better long-range modeling.

**Authors / Org:** Vaswani et al. / Google | **Year:** 2017 | **Lecture section:** Neural ingredients (2010s)

## Problem
Dominant sequence models (RNNs, LSTMs) process tokens step by step, which prevents parallelization and makes long-range dependencies hard to learn. Convolutional approaches improved parallelism but still needed many layers to connect distant positions. The paper asks whether attention alone, without recurrence or convolution, can model sequences.

## Key idea / Method
- Replace recurrence with **self-attention**: every position attends to all others in one step, giving constant path length between any two tokens.
- Scaled dot-product attention: `Attention(Q,K,V) = softmax(QKᵀ / √d_k) V`.
- **Multi-head attention** runs several attention projections in parallel to capture different relations.
- Encoder-decoder stack with residual connections, **layer normalization**, and position-wise feed-forward sublayers.
- **Positional encodings** (sinusoidal) inject order since attention is permutation-invariant.

## Results
Set new state-of-the-art BLEU on WMT 2014 English-German and English-French machine translation while training in a fraction of the time of prior recurrent/convolutional models. Established the architecture that now underpins essentially all large language models.

## Relevance to CS336
This is the foundational architecture of the course. Lecture 1 cites it as the core "neural ingredient." In **A1** you implement a Transformer from scratch (with modern variants: RoPE, RMSNorm, SwiGLU) plus a BPE tokenizer, AdamW, and the training loop. Everything in A2-A5 (systems, scaling, data, alignment) builds on this backbone.

## Links
- [Original source](https://arxiv.org/abs/1706.03762)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

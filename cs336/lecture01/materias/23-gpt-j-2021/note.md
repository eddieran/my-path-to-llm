# GPT-J-6B (Wang, 2021)
> A 6B-parameter open GPT-style autoregressive LM, trained on The Pile, released by EleutherAI as a free GPT-3-class alternative.

**Authors / Org:** Ben Wang & Aran Komatsuzaki (EleutherAI) | **Year:** 2021 | **Lecture section:** Open(-ish) models

## Problem
At the time, capable autoregressive LMs near GPT-3 quality were closed and API-gated. The community lacked an openly available, reproducible model with public weights, training data, and code. GPT-J set out to demonstrate that a competitive multi-billion-parameter LM could be trained and released fully in the open.

## Key idea / Method
- Decoder-only Transformer (~6B params) trained on **The Pile**, EleutherAI's large open text corpus.
- **Parallel attention + feedforward**: both sublayers read the same layer input and their outputs are summed, instead of being applied sequentially: `out = x + Attn(LN(x)) + FFN(LN(x))`. This improves throughput with little quality loss.
- Uses **rotary position embeddings (RoPE)** rather than learned absolute positions.
- Trained with **JAX** (the `mesh-transformer-jax` library) on a **TPU v3-256** pod, leveraging model + data parallelism.
- Released openly: weights, code, and tokenizer, plus a public inference demo.

## Results
Roughly matched GPT-3 6.7B (Curie-class) on many zero-/few-shot benchmarks and was notably strong on code, owing to The Pile's code content. It became a widely used open baseline.

## Relevance to CS336
Lecture 1 cites GPT-J as an early "open(-ish)" model showing that frontier-style LMs can be released transparently. Its design choices recur in the course: RoPE and decoder-only Transformers appear directly in **A1** (BPE tokenizer + Transformer with RoPE/RMSNorm/SwiGLU + AdamW + training loop), and its TPU/JAX parallelism foreshadows the systems topics in **A2**.

## Links
- [Original source](https://arankomatsuzaki.wordpress.com/2021/06/04/gpt-j/)
- [Local snapshot](./source.html)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

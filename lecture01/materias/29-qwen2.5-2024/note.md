# Qwen2.5 (Qwen Team, 2024)
> Alibaba's open Qwen2.5 LLM family, trained on a large multilingual corpus with strong code and math performance across many model sizes.

**Authors / Org:** Qwen Team (Alibaba) | **Year:** 2024 | **Lecture section:** Open(-ish) models

## Problem
Frontier capability had largely concentrated in closed models, leaving the open community without competitive general-purpose LLMs. Qwen2.5 aims to release a strong, broadly capable open(-ish) model family with detailed reporting on data and training, spanning many sizes for both research and deployment.

## Key idea / Method
- A family of dense decoder-only Transformers across a wide range of sizes (sub-billion up to tens of billions of parameters), plus instruction-tuned variants.
- Standard modern recipe: RoPE positional embeddings, RMSNorm, SwiGLU feed-forward, and grouped-query attention (GQA) for efficient inference.
- Pretrained on a very large corpus (~18T tokens) with heavy emphasis on multilingual, code, and math data, plus rebalanced data mixtures.
- Post-training combines large-scale supervised fine-tuning with preference optimization (DPO/RL-style) for alignment.
- Long-context support and specialized Coder/Math model variants.

## Results
Reported as competitive with or surpassing prior open models of similar scale, with particularly strong code, math, and multilingual benchmark results; the largest variants approach strong closed-model quality.

## Relevance to CS336
Lecture 1 cites Qwen2.5 as a leading open(-ish) model whose architecture mirrors what students build in A1 (RoPE + RMSNorm + SwiGLU Transformer, BPE tokenizer, AdamW training loop). Its scale and data-centric recipe also motivate A3 (scaling laws) and A4 (data filtering/curation).

## Links
- [Original source](https://arxiv.org/abs/2412.15115)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

# DeepSeek LLM 67B (DeepSeek-AI, 2024)
> An open 67B LLaMA-style model trained on ~2T tokens, backed by the team's own scaling-law study guiding model/data and hyperparameter choices.

**Authors / Org:** DeepSeek-AI | **Year:** 2024 | **Lecture section:** Open(-ish) models

## Problem
Open LLMs lacked transparent, principled guidance on how to allocate a fixed compute budget between model size and data, and how to set hyperparameters at scale. DeepSeek aims to build a strong open base model ("longtermism") grounded in a careful, reproducible scaling-law analysis rather than ad-hoc choices.

## Key idea / Method
- Train a LLaMA-style decoder Transformer (RMSNorm, SwiGLU, RoPE) at ~7B and 67B scales on ~2T tokens of bilingual (English/Chinese) data.
- 67B uses Grouped-Query Attention (GQA) instead of pure multi-head, and trades width for **increased depth** (more layers).
- Conduct an in-house scaling-law study using **non-embedding FLOPs** as the compute measure (IsoFLOP profiles): fit optimal model size vs. data given budget `C`, plus scaling laws for batch size and learning rate.
- Findings refine Chinchilla-style allocation and inform data quality's effect on the optimal compute split.

## Results
The 67B base and chat models are competitive with or surpass LLaMA-2 70B on many reasoning, math, and code benchmarks, and show strong Chinese-language performance. Scaling-law predictions transfer reliably to the final large-scale runs.

## Relevance to CS336
Lecture 1 cites it as a transparent open(-ish) model whose architecture choices map directly onto **A1** (Transformer with RoPE, RMSNorm, SwiGLU; AdamW; training loop). Its IsoFLOP scaling-law methodology with non-embedding FLOPs is a concrete reference for **A3** (scaling laws).

## Links
- [Original source](https://arxiv.org/abs/2401.02954)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

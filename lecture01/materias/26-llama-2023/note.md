# LLaMA (Touvron, 2023)
> A family of openly released 7-65B foundation LMs trained only on public data that match or beat larger closed models.

**Authors / Org:** Touvron et al. (Meta AI) | **Year:** 2023 | **Lecture section:** Open(-ish) models

## Problem
Strong LLMs (GPT-3, PaLM, Chinchilla) were closed and trained partly on proprietary data, blocking reproducibility and study. LLaMA asks whether competitive foundation models can be trained using only publicly available datasets, and released so the research community can build on them.

## Key idea / Method
- Train dense decoder-only Transformers (7B, 13B, 33B, 65B) exclusively on public corpora (CommonCrawl, C4, GitHub, Wikipedia, books, arXiv, StackExchange).
- Follow Chinchilla-style compute allocation but train smaller models on far more tokens, prioritizing cheap inference over training cost.
- Architecture tweaks for stability/quality:
  - **Pre-norm + RMSNorm:** `RMSNorm(x) = x / sqrt(mean(x^2) + eps) * g`
  - **SwiGLU** feed-forward: `FFN(x) = (Swish(xW1) * xW3) W2`
  - **RoPE** rotary position embeddings applied to queries/keys instead of absolute embeddings.
- AdamW optimizer, cosine schedule, gradient clipping.

## Results
LLaMA-13B outperforms GPT-3 (175B) on most benchmarks despite being ~13x smaller; LLaMA-65B is competitive with Chinchilla-70B and PaLM-540B. Demonstrated that public-data-only training can reach state-of-the-art quality.

## Relevance to CS336
Lecture 1 cites LLaMA as the canonical "open(-ish)" model and the architectural template for the course. Its three ingredients—RoPE, RMSNorm, SwiGLU—plus AdamW are exactly what you implement in **A1** (BPE tokenizer + Transformer + training loop). The recipe was later replicated openly by RedPajama.

## Links
- [Original source](https://arxiv.org/abs/2302.13971)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

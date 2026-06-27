# OLMo 2 (OLMo Team, 2025)
> A fully-open successor to OLMo that improves training stability and data quality while releasing weights, data, and code.

**Authors / Org:** OLMo Team (AI2) | **Year:** 2025 | **Lecture section:** Open(-ish) models

## Problem
Most "open" LLMs release only weights, leaving data, code, and recipes opaque, which blocks reproducible research. The original OLMo proved full openness was feasible but lagged the best open-weight models in quality and suffered training instabilities. OLMo 2 aims to close that gap while staying fully open.

## Key idea / Method
- Fully open release: model weights, pretraining data, training code, intermediate checkpoints, and evaluation tooling.
- Architecture refinements for stability: reordered/QK normalization, `RMSNorm` placement tweaks, and `RoPE` positional embeddings.
- Two-stage pretraining: a large web-heavy stage followed by a high-quality "mid-training" anneal on curated data (Dolmino mix).
- Improved data curation and deduplication, plus a full post-training recipe (SFT, preference tuning, RLVR) yielding OLMo 2-Instruct.
- Released at multiple scales (around 7B and 13B parameters).

## Results
OLMo 2 substantially narrows the gap to leading open-weight models (e.g., Llama and Qwen families) on standard benchmarks, beating comparably sized fully-open models, with markedly better training stability than OLMo 1.

## Relevance to CS336
Lecture 1 cites OLMo 2 as the exemplar of a genuinely open model: the data, code, and recipe transparency mirror what students build end-to-end. Its architecture (RoPE, RMSNorm, SwiGLU) maps directly onto A1 (Transformer + tokenizer + AdamW + training loop), while its data curation informs A4 and post-training touches A5.

## Links
- [Original source](https://arxiv.org/abs/2501.00656)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

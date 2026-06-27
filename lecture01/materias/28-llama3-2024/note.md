# Llama 3 (Dubey et al., 2024)
> Meta's open-weight LLM family scaling a standard dense Transformer to 405B params on ~15T tokens, with a detailed recipe disclosure.

**Authors / Org:** Llama 3 team (Dubey et al.), Meta | **Year:** 2024 | **Lecture section:** Open(-ish) models

## Problem
Frontier models were mostly closed, with little public detail on data, scale, and engineering choices. Llama 3 aims to deliver near-frontier quality as openly released weights, while documenting the full pre-training and post-training recipe so the community can study and build on it.

## Key idea / Method
- A deliberately conventional dense decoder-only Transformer scaled along all axes: more data, more compute, more parameters (8B, 70B, 405B).
- Trained on ~15T tokens of curated, heavily filtered/deduplicated multilingual text and code.
- **Grouped-Query Attention (GQA):** query heads share fewer key/value heads, cutting KV-cache memory and speeding inference at long context.
- A larger **128K-token vocabulary** improves compression (fewer tokens per string) and multilingual coverage.
- Standard components: RoPE positional encoding, RMSNorm, SwiGLU FFN; long-context extension and a multi-stage post-training pipeline (SFT, rejection sampling, DPO).
- "Bet on scale and simplicity" over architectural novelty.

## Results
The 405B model is competitive with leading closed models (e.g., GPT-4-class) across reasoning, coding, and multilingual benchmarks; smaller 8B/70B variants set strong open-weight baselines for their size.

## Relevance to CS336
Cited in Lecture 1 as a leading "open(-ish)" model and a transparent reference recipe. Its core building blocks are exactly what students implement: A1 builds a BPE tokenizer plus a Transformer with RoPE, RMSNorm, and SwiGLU; A5 covers the alignment stages (SFT, DPO) that mirror Llama 3's post-training. Data filtering/dedup echoes A4.

## Links
- [Original source](https://arxiv.org/abs/2407.21783)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

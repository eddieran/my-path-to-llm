# SwiGLU (Shazeer, 2020)
> Swapping the Transformer FFN's ReLU for a Swish-gated linear unit (SwiGLU) gives consistently better quality.

**Authors / Org:** Noam Shazeer (Google) | **Year:** 2020 | **Lecture section:** Architecture variants

## Problem
The standard Transformer feed-forward block, `FFN(x) = ReLU(xW1)W2`, is a simple two-layer MLP. Gated Linear Units (GLUs) had shown promise elsewhere, raising the question of whether replacing the ReLU activation with a gated variant improves the FFN sublayer in Transformers.

## Key idea / Method
- A GLU multiplies a linear projection by a gated (activated) projection elementwise, then projects out.
- SwiGLU uses the Swish/SiLU activation as the gate:
  - `SwiGLU(x) = (Swish(xW1) ⊙ xV) W2`
- This adds a third weight matrix (`W1`, `V`, `W2`) versus the usual two.
- To keep parameter/compute count comparable, the hidden dimension is scaled by 2/3.
- Also evaluates GEGLU, ReGLU, and other GLU variants.

## Results
Across T5-style span-corruption pretraining and downstream tasks, GLU variants (especially SwiGLU and GEGLU) achieve lower perplexity and better fine-tuning quality than the plain ReLU/GELU FFN, at matched parameter budget. Shazeer wryly attributes the gains to "divine benevolence."

## Relevance to CS336
Lecture 1 cites SwiGLU as a now-standard architecture variant (used in PaLM, LLaMA, etc.). In A1 you implement the Transformer's FFN as SwiGLU, including the 2/3 hidden-dim scaling, alongside RoPE and RMSNorm.

## Links
- [Original source](https://arxiv.org/abs/2002.05202)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#architecture)

# Scaling Laws for Neural Language Models (Kaplan, 2020)
> Language model loss falls as a smooth power law in model size, dataset size, and compute, enabling principled scaling.

**Authors / Org:** Kaplan et al. (OpenAI) | **Year:** 2020 | **Lecture section:** Scaling & the closed era

## Problem
Before this work, picking model size, dataset size, and training budget was largely guesswork. The paper asks whether transformer language-model performance is predictable: how does the loss depend on scale, and how should a fixed compute budget be allocated between making the model bigger versus training on more data?

## Key idea / Method
- Train many transformer LMs while sweeping model size (N, non-embedding params), dataset size (D, tokens), and compute (C).
- When not bottlenecked by the others, test loss follows a power law in each: roughly `L(N) ≈ (Nc/N)^α`, similarly for D and C.
- Architectural details (depth vs. width, etc.) matter far less than total scale.
- Larger models are more sample-efficient: they reach a given loss using fewer tokens.
- Implication: for a fixed compute budget, scale model size aggressively and stop training well before convergence.

## Results
Loss curves are strikingly smooth and predictable across many orders of magnitude. Power-law trends hold over a wide range, letting one extrapolate the gains from added scale, which motivated the GPT-3-era push toward ever-larger models.

## Relevance to CS336
Lecture 1 cites this as the foundation of the "scaling" mindset behind the closed era. Scaling-law fitting and compute-allocation reasoning are the subject of assignment A3 (scaling laws).

## Links
- [Original source](https://arxiv.org/abs/2001.08361)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#scaling)

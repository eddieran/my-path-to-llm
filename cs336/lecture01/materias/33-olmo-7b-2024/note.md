# OLMo (Groeneveld, 2024)
> A fully open 7B language model release — weights, training data, code, and logs — built to make LLM science reproducible.

**Authors / Org:** Groeneveld et al. (Allen Institute for AI, AI2) | **Year:** 2024 | **Lecture section:** Open(-ish) models

## Problem
Most "open" models release weights but withhold training data, code, and logs, so the community cannot study or reproduce how capabilities arise. OLMo aims to open the *entire* pipeline, turning LLMs into objects of genuine scientific study rather than black boxes.

## Key idea / Method
- Release everything: model weights and checkpoints, the **Dolma** pretraining corpus (~2.46T tokens), training/eval code, and full training logs.
- Decoder-only Transformer with deliberate stability/efficiency choices:
  - **No biases** in any linear layer.
  - **Non-parametric LayerNorm** (no learnable gain/bias).
  - **SwiGLU** feed-forward: `FFN(x) = (Swish(xW1) ⊙ xV) W2`.
  - RoPE positional embeddings.
- Trained at 7B scale on heterogeneous hardware: AMD **MI250X** GPUs (LUMI) and NVIDIA **A100** (MosaicML), demonstrating cross-platform reproducibility.

## Results
Competitive with contemporaneous open-weight 7B models (e.g., Llama 2, MPT, Falcon) on standard downstream benchmarks, while uniquely shipping the data and logs needed to audit and replicate the result.

## Relevance to CS336
Cited as the canonical "fully open" model — the transparency ideal the course embraces. Its architecture (SwiGLU, RoPE, RMSNorm-style normalization, no biases) mirrors what you build in **A1** (Transformer + AdamW + training loop), and its open Dolma pipeline foreshadows **A4** (data filtering/dedup).

## Links
- [Original source](https://arxiv.org/abs/2402.00838)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

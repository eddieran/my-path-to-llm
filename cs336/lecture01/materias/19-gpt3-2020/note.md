# GPT-3 (Brown, 2020)
> A 175B-parameter autoregressive LM that performs many tasks from a few in-context examples, with no gradient updates.

**Authors / Org:** Brown et al. / OpenAI | **Year:** 2020 | **Lecture section:** Scaling & the closed era

## Problem
Pretrained models still needed task-specific fine-tuning on large labeled datasets to perform well. This is unlike how humans adapt from a few examples or a short instruction. The question: can scaling a single language model far enough remove the need for fine-tuning, turning generic next-token prediction into a flexible, general-purpose task solver?

## Key idea / Method
- Scale up the GPT-2 recipe massively: a dense decoder-only Transformer with ~175B parameters trained on ~300B tokens of filtered web/book text.
- **In-context learning:** condition the frozen model on a natural-language prompt plus K demonstrations, then let it continue; evaluate zero-shot, one-shot, and few-shot without any weight updates.
- Uses **alternating dense and locally-banded sparse attention** layers (Sparse Transformer pattern) to manage cost.
- Objective is standard autoregressive likelihood: `maximize Σ log P(x_t | x_<t)`.

## Results
Few-shot performance scales smoothly and predictably with model size; the largest model is competitive with or beats fine-tuned baselines on several QA, translation, and cloze tasks. Strong on novel tasks (arithmetic, word unscrambling) but weak on some reasoning and comparison tasks, and prone to bias.

## Relevance to CS336
Lecture 1 cites GPT-3 as the landmark of the "closed era": the moment scale alone unlocked in-context learning, and the point where labs stopped releasing weights and details. It motivates the scaling-laws thread (A3) and the architecture/training stack students build in A1 (Transformer + AdamW + training loop). Its dense+sparse attention foreshadows the systems work in A2.

## Links
- [Original source](https://arxiv.org/abs/2005.14165)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#scaling)

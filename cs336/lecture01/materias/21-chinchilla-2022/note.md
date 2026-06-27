# Chinchilla (Hoffmann, 2022)
> For a fixed compute budget, model size and training tokens should scale roughly equally (~20 tokens/param), beating much larger but undertrained models.

**Authors / Org:** Hoffmann et al. / DeepMind | **Year:** 2022 | **Lecture section:** Scaling & the closed era

## Problem
Earlier scaling work (Kaplan et al.) suggested most extra compute should go into making models bigger, keeping data nearly fixed. This produced large but data-starved models (e.g. Gopher, GPT-3). The question: given a fixed compute budget, what is the optimal split between parameters and training tokens?

## Key idea / Method
- Train many models across a wide range of sizes and token counts; fit the compute-optimal frontier.
- Three estimation approaches (fix model size and vary tokens; IsoFLOP curves; fit a parametric loss surface) all agree.
- Key result: parameters `N` and tokens `D` should grow in roughly equal proportion as compute `C ≈ 6ND` increases, giving the heuristic `D ≈ 20 × N`.
- Implication: most contemporary LLMs were too big and trained on too little data.
- Per-budget tuning matters: the learning-rate schedule (cosine decay length) should match the token budget.

## Results
- Chinchilla (~70B params, ~1.4T tokens) uses the same compute as Gopher (~280B) but is 4x smaller and trained on 4x more data.
- It outperforms Gopher, GPT-3, and Jurassic-1 across language modeling and downstream benchmarks (e.g. MMLU), while being cheaper to fine-tune and run at inference.

## Relevance to CS336
Lecture 1 cites it as the canonical compute-optimal scaling result framing the "closed era" of frontier LLMs. It motivates A3 (scaling laws), where students fit IsoFLOP-style curves to predict optimal model/data allocation under a compute budget, and informs data-budget reasoning throughout the course.

## Links
- [Original source](https://arxiv.org/abs/2203.15556)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#scaling)

# SOAP: Stabilizing Shampoo with Adam (Vyas, 2024)
> SOAP runs Adam in Shampoo's slowly-updated eigenbasis, giving an efficient approximate second-order optimizer that is faster and more stable than either alone.

**Authors / Org:** Vyas et al. (Harvard) | **Year:** 2024 | **Lecture section:** Training: optimizers & schedules

## Problem
Adam(W) is the LLM default but ignores curvature/correlations between parameters. Shampoo is an approximate second-order method that preconditions with per-layer Kronecker-factored matrices, often converging in fewer steps, but it is finicky: extra hyperparameters, costly eigendecompositions, and instability. The question: can we keep Shampoo's curvature benefit while recovering Adam's simplicity and robustness?

## Key idea / Method
- Shampoo's preconditioner can be viewed as Adafactor/Adam run in a rotated coordinate system defined by the eigenvectors of Shampoo's factor matrices.
- SOAP keeps that **eigenbasis** but runs **standard Adam inside it**: project gradients into the basis, do Adam's per-coordinate moment update, project back.
- The expensive eigendecomposition is **amortized** — the basis is refreshed only every few hundred steps, so per-step cost is near Adam.
- Net update: `g_rot = Qᵀ g; update = Q · Adam(g_rot)`, where `Q` is Shampoo's eigenbasis.
- Reduces Shampoo's hyperparameters to essentially Adam's plus a preconditioning frequency.

## Results
On LLM pretraining, SOAP reaches a target loss in meaningfully fewer steps and less wall-clock time than AdamW, and is more stable and easier to tune than vanilla Shampoo, with modest memory overhead.

## Relevance to CS336
Lecture 1 lists it under optimizers/schedules as the frontier beyond AdamW: an efficient approximate second-order method ("Adam in Shampoo's eigenbasis") that pushes training efficiency. A1 implements the AdamW baseline and training loop; SOAP is cited as context for where optimizer research is heading, not implemented.

## Links
- [Original source](https://arxiv.org/abs/2409.11321)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#training)

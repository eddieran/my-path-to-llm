# DeepSeek-R1 (DeepSeek-AI, 2025)
> An open reasoning model that learns long chain-of-thought largely through reinforcement learning (GRPO), reaching frontier-level reasoning.

**Authors / Org:** DeepSeek-AI | **Year:** 2025 | **Lecture section:** Open(-ish) models

## Problem
Strong reasoning in LLMs had been pursued mainly via supervised fine-tuning on curated chains-of-thought. The open question: can reasoning ability instead be *incentivized* directly through RL with verifiable rewards, with minimal human-labeled reasoning traces? DeepSeek-R1 tests whether reasoning emerges from reward optimization alone.

## Key idea / Method
- **RL-driven reasoning:** Start from a base model and apply large-scale RL on tasks with checkable answers (math, code), rewarding correctness and format rather than imitating human traces.
- **GRPO (Group Relative Policy Optimization):** A critic-free policy-gradient method that samples a group of outputs per prompt and normalizes rewards within the group as the advantage: `A_i = (r_i - mean(r)) / std(r)`. This removes the value network used in PPO, cutting memory/compute.
- **R1-Zero vs R1:** R1-Zero uses pure RL (no SFT) and shows emergent long CoT and self-verification, but messy output. R1 adds a small cold-start SFT stage plus multi-stage RL for readability and alignment.
- **Distillation:** R1's reasoning is distilled into smaller dense models.

## Results
Pure RL produced emergent behaviors: lengthening chains-of-thought, reflection, and "aha" self-correction. R1 reaches reasoning performance competitive with leading closed models on math/coding/reasoning benchmarks, as a fully open release.

## Relevance to CS336
Cited as a current frontier open(-ish) model and a flagship case for RL-based post-training. Its GRPO algorithm is exactly the method implemented in **A5 (alignment: SFT, DPO, GRPO)**, making R1 the motivating real-world example for that assignment.

## Links
- [Original source](https://arxiv.org/abs/2501.12948)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

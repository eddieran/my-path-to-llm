# GRPO / DeepSeekMath (Shao, 2024)
> DeepSeekMath trains a strong open math LLM and introduces GRPO, a value-function-free PPO variant using group-relative advantages.

**Authors / Org:** Shao et al. (DeepSeek) | **Year:** 2024 | **Lecture section:** Alignment

## Problem
Closed models dominated mathematical reasoning, and open models lagged. The paper asks how to build a competitive open math LLM, and how to do RL fine-tuning more cheaply: standard PPO needs a separate value (critic) network roughly the size of the policy, which is memory- and compute-heavy.

## Key idea / Method
- **DeepSeekMath corpus:** large-scale math-focused web data, mined and filtered, used for continued pretraining of a base model, then SFT.
- **GRPO (Group Relative Policy Optimization):** a PPO variant that **drops the value function** entirely.
- For each prompt, sample a **group** of G outputs; score each with the reward model.
- Compute a **group-relative advantage** by normalizing rewards within the group: `A_i = (r_i - mean(r)) / std(r)`.
- Optimize the usual clipped surrogate objective with this advantage, plus a KL penalty to the reference policy.
- Removing the critic halves the trainable model footprint and stabilizes RL with rule-checkable rewards (e.g. correct final answer).

## Results
The 7B-scale model reaches strong open-model performance on competition math benchmarks (e.g. MATH, GSM8K), and GRPO improves reasoning over the SFT baseline while using less memory than PPO.

## Relevance to CS336
Lecture 1 cites GRPO as the modern RL alignment method. It is implemented in **A5** (alignment: SFT, DPO, GRPO), where students build group-relative advantage RL on top of their trained model.

## Links
- [Original source](https://arxiv.org/abs/2402.03300)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#alignment)

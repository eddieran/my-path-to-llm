# PPO (Schulman, 2017)
> A clipped-objective policy-gradient method that stabilizes RL training with simple first-order optimization and multiple minibatch epochs per data batch.

**Authors / Org:** Schulman et al. (OpenAI) | **Year:** 2017 | **Lecture section:** Alignment

## Problem
Policy-gradient methods are sample-inefficient and unstable: a single step can move the policy too far and collapse performance. Trust Region Policy Optimization (TRPO) fixes this with a hard KL constraint, but its second-order, constrained optimization is complex and hard to use with shared parameters or dropout. The question: get TRPO-like reliability with plain SGD.

## Key idea / Method
- Define the probability ratio `r(θ) = π_θ(a|s) / π_θ_old(a|s)` and advantage estimate `Â`.
- Optimize a **clipped surrogate objective** that removes incentive to push the ratio far from 1:
  `L = E[ min( r·Â , clip(r, 1−ε, 1+ε)·Â ) ]` (typically ε ≈ 0.2).
- The clip acts as a cheap, first-order trust region — no KL constraint or conjugate-gradient solve.
- Run several epochs of minibatch SGD over each batch of collected trajectories; combine with a value-function loss and entropy bonus.

## Results
PPO matches or beats TRPO and A2C across continuous-control (MuJoCo) and Atari benchmarks while being far simpler to implement and tune. It became the default deep-RL algorithm for its stability and ease of use.

## Relevance to CS336
Lecture 1 cites PPO as the RL backbone of RLHF: after SFT, a reward model scores outputs and PPO updates the policy LM. The course's alignment assignment (A5: SFT, DPO, GRPO) works in this lineage — GRPO is a PPO variant that drops the value network, so understanding PPO's clipped objective is the foundation for A5.

## Links
- [Original source](https://arxiv.org/abs/1707.06347)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#alignment)

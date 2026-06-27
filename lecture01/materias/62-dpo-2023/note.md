# DPO: Direct Preference Optimization (Rafailov, 2023)
> Align language models to human preferences with a single classification-style loss, skipping the reward model and RL loop.

**Authors / Org:** Rafailov et al. (Stanford) | **Year:** 2023 | **Lecture section:** Alignment

## Problem
Standard RLHF aligns models in two stages: fit a separate reward model to preference data, then optimize the policy against it with RL (PPO). This pipeline is complex, unstable, and expensive to tune. The question: can we optimize the same preference objective directly on the policy, without an explicit reward model or online RL?

## Key idea / Method
- RLHF's KL-constrained reward objective has a closed-form optimal policy, which lets you express the reward in terms of the policy itself: `r(x,y) = β·log(π(y|x)/π_ref(y|x)) + const`.
- Substituting this into the Bradley-Terry preference model turns reward learning into a simple binary classification loss over preferred (`y_w`) vs. dispreferred (`y_l`) pairs.
- Loss: `−log σ(β·[log(π(y_w|x)/π_ref(y_w|x)) − log(π(y_l|x)/π_ref(y_l|x))])`.
- The reference policy `π_ref` (the SFT model) anchors the update; `β` controls divergence. No reward model, no sampling, no RL.

## Results
DPO matches or exceeds PPO-based RLHF on sentiment control, summarization, and dialogue, while being far simpler and more stable to train. It became a default alignment recipe.

## Relevance to CS336
Lecture 1 cites DPO as the simple, RL-free alternative for preference alignment. It is implemented in A5 (alignment), alongside SFT and GRPO, as a core post-training method students build.

## Links
- [Original source](https://arxiv.org/abs/2305.18290)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#alignment)

# AI and Efficiency (Hernandez, 2020)
> Measures algorithmic progress: the compute needed to hit a fixed ImageNet accuracy fell ~44x from 2012–2019.

**Authors / Org:** Danny Hernandez & Tom Brown (OpenAI) | **Year:** 2020 | **Lecture section:** Framing: more is different

## Problem
Most progress narratives track raw compute or hardware (Moore's law) and final accuracy, but ignore how much better the *algorithms themselves* have become. The authors ask: holding capability fixed, how fast is the compute cost of reaching it falling due to better methods, not just bigger machines?

## Key idea / Method
- Define **algorithmic efficiency** as the factor reduction in compute (FLOPs) needed to reach a fixed performance target.
- Pick a benchmark anchor — AlexNet-level ImageNet top-5 accuracy — and find the minimum training compute to match it over time.
- Conceptual decomposition: `accuracy = efficiency x resources` — outcomes come from both better algorithms and more compute/data.
- Compute (not parameters) is the natural unit because it captures the full training cost.

## Results
- Reaching AlexNet-level ImageNet accuracy took ~**44x less compute in 2019 than in 2012**, a doubling of algorithmic efficiency roughly every 16 months — outpacing Moore's law over the same period.
- Similar efficiency gains observed in other domains (e.g., translation, Go/Atari RL).

## Relevance to CS336
Cited in Lecture 1's "more is different" framing to argue that capability is a product of *both* algorithmic ingenuity and raw resources, motivating a course that builds models end-to-end rather than only scaling. The `efficiency x resources` lens recurs throughout: efficient kernels and parallelism (A2), scaling laws (A3), and data work (A4) all push the efficiency term, while the assignments train you to extract more capability per FLOP.

## Links
- [Original source](https://arxiv.org/abs/2005.04305)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#framing)

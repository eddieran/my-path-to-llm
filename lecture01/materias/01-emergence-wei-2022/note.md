# Emergent Abilities of LLMs (Wei, 2022)
> Some capabilities are absent in small models but appear abruptly past a scale threshold, unpredictable from smaller-model performance.

**Authors / Org:** Wei et al. (Google / DeepMind) | **Year:** 2022 | **Lecture section:** Framing: more is different

## Problem
Scaling laws describe smooth, predictable loss improvements with model/data/compute. But do all capabilities improve smoothly? This paper asks whether some abilities are qualitatively new at scale rather than gradual, challenging the assumption that small-model behavior extrapolates to large models.

## Key idea / Method
- Defines an **emergent ability**: one that is near-random at small scale but jumps sharply once a model crosses some scale threshold.
- Surveys many models (GPT-3, LaMDA, PaLM, etc.) across benchmarks, plotting accuracy vs. scale (params / training FLOPs).
- Identifies emergence in few-shot tasks (e.g. multi-step arithmetic, word unscrambling) and in prompting techniques (chain-of-thought, instruction tuning) that only help once models are large enough.
- Key signature: a flat-then-sharp curve, not a smooth ramp.

## Results
For a range of tasks, performance hovers at chance until a critical scale, then rises steeply. The threshold differs per task. Conclusion: capability gains are not always smoothly predictable from smaller models — "more is different."

## Relevance to CS336
Lecture 1 cites it under "Framing: more is different" to motivate why scale matters and why building/training large models (not just small ones) is the course's focus. It frames the scaling-laws work (A3) and sets expectations that bigger systems can behave qualitatively differently. (Note: later work argues some "emergence" is an artifact of discontinuous metrics — worth keeping in mind.)

## Links
- [Original source](https://arxiv.org/abs/2206.07682)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#framing)

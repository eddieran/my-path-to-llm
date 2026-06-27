# InstructGPT (Ouyang, 2022)
> Aligns GPT-3 to user intent via supervised fine-tuning plus RLHF, making a 1.3B model preferred over the 175B base.

**Authors / Org:** Ouyang et al. (OpenAI) | **Year:** 2022 | **Lecture section:** Alignment

## Problem
Large pretrained LMs (e.g. GPT-3) optimize next-token likelihood, not "do what the user asked." They often produce untruthful, unhelpful, or toxic outputs and require careful prompting. The gap: how to make models reliably follow natural-language instructions and reflect human preferences.

## Key idea / Method
A three-stage RLHF pipeline:
- **SFT:** fine-tune the base LM on human-written demonstrations of desired responses to prompts.
- **Reward model (RM):** collect human rankings over multiple model outputs; train a model to score outputs, using a pairwise preference loss `loss = -log σ(r(x, y_w) − r(x, y_l))` (chosen `y_w` vs rejected `y_l`).
- **PPO:** optimize the SFT policy against the RM reward with reinforcement learning, adding a per-token KL penalty to the SFT policy to prevent reward hacking / drift.

## Results
Labelers prefer InstructGPT outputs over GPT-3, even when the InstructGPT model is ~100x smaller (1.3B vs 175B). Gains in following instructions, truthfulness, and reduced toxicity, with only minor regressions on standard NLP benchmarks ("alignment tax").

## Relevance to CS336
Lecture 1 cites it as the canonical recipe for turning a raw pretrained model into an instruction-following assistant — the origin of the SFT to reward-model to PPO pattern. It motivates the course's alignment unit: A5 implements alignment methods (SFT, DPO, GRPO), the practical successors to this PPO-based pipeline.

## Links
- [Original source](https://arxiv.org/abs/2203.02155)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#alignment)

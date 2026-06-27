# LIMA: Less Is More for Alignment (Zhou, 2023)
> Roughly 1,000 carefully curated SFT examples can align a strong base model, suggesting capabilities are learned in pretraining and alignment mostly surfaces them.

**Authors / Org:** Zhou et al. (Meta) | **Year:** 2023 | **Lecture section:** Alignment

## Problem
Standard alignment pipelines (large-scale instruction tuning plus RLHF) use enormous datasets and complex reward optimization. LIMA asks how much of that is actually necessary: how much knowledge and behavior is acquired during pretraining versus instilled during alignment?

## Key idea / Method
- **Superficial Alignment Hypothesis:** a model's knowledge and capabilities are learned almost entirely in pretraining; alignment mainly teaches the *format/style* for interacting with users and which subdistribution to draw from.
- Take a strong pretrained base model (a 65B LLaMA) and fine-tune with only **~1,000 carefully curated prompt-response pairs**, hand-selected for quality, diversity, and consistent helpful tone.
- **No RLHF, no reward model, no preference optimization** — plain supervised fine-tuning (SFT) only.
- Emphasis is on data *quality and diversity* over quantity; scaling up noisy examples helped little.

## Results
- In human preference studies, LIMA's outputs were competitive with or preferred over much more heavily aligned models on many prompts.
- Strong generalization to unseen instructions and multi-turn dialogue despite the tiny dataset.
- Supports the claim that SFT surfaces latent skills rather than teaching new ones.

## Relevance to CS336
Lecture 1 cites LIMA in the Alignment overview to frame the pretraining-vs-alignment split: base models hold the capability, and a small amount of high-quality SFT elicits it. This motivates the course's alignment work in **A5 (SFT, DPO, GRPO)** and informs why data curation quality matters more than scale.

## Links
- [Original source](https://arxiv.org/abs/2305.11206)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#alignment)

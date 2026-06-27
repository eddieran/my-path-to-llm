# GPT-4 Technical Report (OpenAI, 2023)
> A large multimodal frontier model whose report reports strong benchmark results but withholds architecture, data, and training details.

**Authors / Org:** OpenAI | **Year:** 2023 | **Lecture section:** Open(-ish) models

## Problem
By 2023 frontier LLM capabilities were advancing fast, but the leading models were increasingly closed. The question this report addresses is how far a large multimodal Transformer can be pushed on hard reasoning and exam-style tasks, while documenting capabilities and safety rather than how the model was built.

## Key idea / Method
- A large Transformer-based model pretrained to predict the next token, then aligned with RLHF (supervised fine-tuning plus reinforcement learning from human feedback).
- Multimodal: accepts both image and text inputs, produces text outputs.
- Introduces "predictable scaling": loss and some capabilities are forecast from much smaller runs before training the full model.
- Deliberately discloses no architecture (size, layers), no training data, no compute, and no training method details, citing competition and safety.

## Results
Reports human-level performance on many professional and academic benchmarks (e.g., a high score on a simulated bar exam, strong results across academic and coding evaluations), with large gains over GPT-3.5, plus extensive safety and red-teaming analysis.

## Relevance to CS336
Lecture 1 cites GPT-4 as the canonical closed frontier model: a report that gives essentially no architecture or data details, motivating CS336's "build it yourself from scratch" philosophy. It contrasts with open(-ish) models and grounds why the assignments (A1 BPE + Transformer + AdamW; A3 scaling laws) reconstruct what such reports omit.

## Links
- [Original source](https://arxiv.org/abs/2303.08774)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

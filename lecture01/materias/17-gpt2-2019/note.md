# GPT-2 (Radford, 2019)
> A 1.5B-parameter decoder-only LM trained on web text that generates fluent prose and shows the first signs of zero-shot task transfer.

**Authors / Org:** Radford et al. / OpenAI | **Year:** 2019 | **Lecture section:** Scaling & the closed era

## Problem
NLP systems were narrow specialists, each trained with task-specific supervised data. Could a single model trained only to predict the next token learn many tasks implicitly, then perform them with no fine-tuning? GPT-2 tests whether scaling an unsupervised language model unlocks general, transferable capability.

## Key idea / Method
- Same decoder-only Transformer recipe as GPT, scaled up to ~1.5B parameters and trained on WebText (curated outbound Reddit links).
- Pure language-modeling objective: maximize `P(x) = Π_t P(x_t | x_{<t})`. No supervised heads.
- Zero-shot framing: tasks (translation, QA, summarization) are posed as natural-language prompts; the model answers by continuation alone.
- Byte-level BPE tokenizer: BPE over raw bytes, giving a closed 256-byte base vocabulary that never produces unknown tokens for any Unicode string.
- Pioneered staged release: weights released gradually over months out of misuse concern.

## Results
Strong fluency and coherence over long passages. State-of-the-art on several language-modeling benchmarks in zero-shot, and non-trivial (though below supervised) zero-shot performance on reading comprehension, summarization, and translation. Capability scaled smoothly with model size.

## Relevance to CS336
Lecture 1 cites GPT-2 as a landmark in the scaling / closed-model era and as the origin of byte-level BPE. Its tokenizer is exactly what you build in A1 (BPE tokenizer), and its decoder-only Transformer + LM training loop is the backbone reimplemented in A1.

## Links
- [Original source](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#scaling)

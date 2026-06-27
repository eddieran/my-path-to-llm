# BLT: Byte Latent Transformer (Pagnoni, 2024)
> A tokenizer-free LLM that groups raw bytes into dynamically sized patches via an entropy model, matching BPE-based models at scale.

**Authors / Org:** Pagnoni et al. (Meta) | **Year:** 2024 | **Lecture section:** Tokenization

## Problem
Standard LLMs depend on a fixed BPE/subword tokenizer, which is brittle to noise, misspellings, and rare/multilingual scripts, and wastes compute by spending equal effort on every token regardless of difficulty. Can a model learn directly from bytes while staying competitive in compute and quality with tokenized models?

## Key idea / Method
- Operate on raw **bytes**, dynamically grouped into **patches** (variable-length units) instead of fixed tokens.
- Patch boundaries are set by a small **entropy model**: cut where next-byte uncertainty is high, so predictable spans become long patches and hard spans get more compute.
- Architecture: lightweight **local encoder** (bytes -> patch reps), a large **latent/global Transformer** over patches, and a **local decoder** (patch reps -> bytes).
- Compute scales with number of patches, not bytes, so the model spends FLOPs where data is hard — a controllable efficiency knob absent in fixed tokenizers.

## Results
At training-FLOP-matched scale, BLT matches or beats strong BPE models (e.g. Llama-3-style) while improving robustness to noisy input and on character-level/low-resource tasks, and can trade patch size for inference efficiency.

## Relevance to CS336
Cited in Lecture 1 as the leading evidence that tokenization may be replaceable: dynamic entropy-based byte patching matches BPE without a fixed vocabulary. It frames why the course still teaches BPE (A1 builds a BPE tokenizer) while flagging tokenizer-free directions as an open research frontier.

## Links
- [Original source](https://arxiv.org/abs/2412.09871)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#tokenization)

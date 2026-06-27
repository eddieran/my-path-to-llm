# T-FREE (Deiseroth, 2024)
> A tokenizer-free LLM that embeds words directly via sparse, hashed character-trigram activations, shrinking the embedding/output layer dramatically.

**Authors / Org:** Deiseroth et al. (Aleph Alpha) | **Year:** 2024 | **Lecture section:** Tokenization

## Problem
Subword tokenizers (BPE, Unigram) require a large fixed vocabulary, a costly training step over a corpus, and huge embedding/output matrices. They also waste capacity on near-duplicate tokens, handle morphology poorly, and overfit to one language's whitespace and script conventions. T-FREE asks whether we can drop the subword tokenizer entirely.

## Key idea / Method
- Split text on whitespace into words; encode each word by its set of overlapping **character trigrams** rather than a vocabulary lookup.
- Each trigram is **hashed** to multiple indices in a fixed-size embedding table; a word's embedding is the (sparse, multi-hot) sum of its trigram entries: `emb(word) = Σ_{t∈trigrams} E[hash(t)]`.
- The same sparse hashed representation defines the output layer, so prediction is over trigram-pattern activations, not a token softmax.
- Sparsity + hashing exploit morphological overlap (similar words share trigrams), enabling a much smaller embedding layer and better cross-lingual transfer.

## Results
Matches or approaches subword-tokenizer baselines on standard benchmarks while cutting embedding-layer parameters by a large factor (reported as roughly an order of magnitude). Improves robustness and cross-lingual/low-resource performance versus fixed-vocabulary models.

## Relevance to CS336
Lecture 1 cites T-FREE as the tokenizer-free alternative in the tokenization discussion, contrasting it with byte-level and subword schemes and motivating why vocabulary/embedding size matters. It frames the design space A1 implements concretely (A1 = BPE tokenizer + Transformer with RoPE, RMSNorm, SwiGLU + AdamW + training loop); T-FREE is the "what if no BPE" counterpoint, not itself implemented.

## Links
- [Original source](https://arxiv.org/abs/2406.19223)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#tokenization)

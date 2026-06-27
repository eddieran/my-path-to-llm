# BPE for NMT (Sennrich, 2016)
> Adapts byte-pair encoding to neural machine translation, segmenting words into subword units for an open vocabulary that handles rare and unseen words.

**Authors / Org:** Sennrich, Haddow & Birch (U. Edinburgh) | **Year:** 2016 | **Lecture section:** Tokenization

## Problem
NMT systems used a fixed word vocabulary, so rare words, names, and morphologically complex forms became out-of-vocabulary `<UNK>` tokens that the model could neither read nor produce. Back-off dictionaries and copy mechanisms were brittle. The question: how can a model translate an effectively open vocabulary with a small, fixed set of symbols?

## Key idea / Method
- Repurpose byte-pair encoding (a compression algorithm) for word segmentation: split text into characters, then iteratively merge the most frequent adjacent symbol pair.
- Each merge adds one entry to the vocabulary; the number of merges is a tunable knob trading vocabulary size against sequence length.
- `merge = argmax over pairs of count(pair)`, repeated until the target vocab size is reached.
- Frequent words stay whole; rare words decompose into known subword pieces, enabling generation of unseen words from seen parts.
- Fully data-driven, deterministic, and language-agnostic.

## Results
BPE-based subword models improved translation of rare and unseen words and raised BLEU over word-level and back-off-dictionary baselines on English-German and English-Russian, all with a compact fixed vocabulary.

## Relevance to CS336
Lecture 1 cites this as the origin of the subword tokenization scheme underlying essentially every modern LM tokenizer. BPE is the algorithm you implement from scratch in A1 (BPE tokenizer + Transformer with RoPE, RMSNorm, SwiGLU + AdamW + training loop), making this paper directly load-bearing for the first assignment.

## Links
- [Original source](https://arxiv.org/abs/1508.07909)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#tokenization)

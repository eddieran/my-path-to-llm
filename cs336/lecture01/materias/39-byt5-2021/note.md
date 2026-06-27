# ByT5: Token-Free Byte-to-Byte Models (Xue et al., 2021)
> A token-free Transformer that reads and writes raw UTF-8 bytes, removing tokenizers at the cost of longer sequences and more compute.

**Authors / Org:** Xue et al. (Google) | **Year:** 2021 | **Lecture section:** Tokenization

## Problem
Subword tokenizers (BPE, WordPiece, SentencePiece) add a brittle preprocessing stage: fixed vocabularies, poor handling of rare words, typos, and many languages, plus a large embedding table. The paper asks whether we can drop tokenization entirely and let the model operate on raw bytes.

## Key idea / Method
- Modify mT5 to consume and emit **UTF-8 bytes** directly; vocabulary is just the 256 byte values plus a few special tokens.
- No tokenizer, no large subword embedding matrix; the freed parameters are reallocated to Transformer layers.
- Because byte sequences are much longer than subword sequences, the encoder is made **heavier/deeper** (encoder-heavy) to absorb the extra length cost.
- Trained with the same span-corruption objective as T5/mT5, but spans are measured in bytes.

## Results
- Competitive with mT5 on standard benchmarks, especially at smaller model sizes and on generation tasks.
- Markedly more **robust to noise** (typos, casing, character-level corruption) and to multilingual/out-of-vocabulary text.
- Cost: longer sequences mean higher compute and slower inference; gains shrink at the largest scales.

## Relevance to CS336
Lecture 1 cites ByT5 as the token-free extreme on the tokenization spectrum: it shows why bytes are robust but compute-heavy and "not yet scaled to the frontier," motivating why A1 still builds a **BPE tokenizer** rather than feeding raw bytes to the Transformer.

## Links
- [Original source](https://arxiv.org/abs/2105.13626)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#tokenization)

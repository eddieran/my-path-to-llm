# Seq2Seq (Sutskever, 2014)
> An encoder-decoder LSTM that reads a whole source sentence into one fixed vector, then decodes the target sentence end-to-end.

**Authors / Org:** Sutskever, Vinyals, Le (Google) | **Year:** 2014 | **Lecture section:** Neural ingredients (2010s)

## Problem
Deep neural nets handled fixed-size inputs well but struggled with mapping variable-length sequences to variable-length sequences, as in machine translation. Prior systems relied on hand-engineered statistical MT pipelines. The question: can a single general neural network learn sequence-to-sequence mapping end-to-end?

## Key idea / Method
- Two LSTMs: an **encoder** reads the source tokens and compresses them into one fixed-length vector (its final hidden state); a **decoder** LSTM generates the target tokens from that vector.
- Decoding is autoregressive: `p(y) = ∏_t p(y_t | v, y_1..y_{t-1})`, where `v` is the source representation.
- Used deep (4-layer) LSTMs to handle long-range dependencies.
- Trick: **reverse the source word order** so early source words sit closer to early target words, easing optimization.
- Beam search at inference for the best output sequence.

## Results
Achieved competitive-to-better BLEU on English-to-French WMT translation versus a strong phrase-based statistical MT baseline, and reranking the baseline's outputs improved it further. Showed long sentences were handled well and learned sensible phrase/word-order representations.

## Relevance to CS336
Cited in Lecture 1 as a core "neural ingredient" of the 2010s: the encoder-decoder paradigm and autoregressive generation that the Transformer later supercharges. It motivates the sequence-modeling and autoregressive language-model objective you build in A1 (Transformer + training loop), framing why fixed-vector bottlenecks gave way to attention.

## Links
- [Original source](https://arxiv.org/abs/1409.3215)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

# Attention for NMT (Bahdanau, 2015)
> Introduced the attention mechanism so an NMT decoder dynamically attends over all encoder states instead of one fixed context vector.

**Authors / Org:** Bahdanau, Cho, Bengio (Université de Montréal / Jacobs University) | **Year:** 2015 | **Lecture section:** Neural ingredients (2010s)

## Problem
Earlier encoder-decoder NMT (e.g. Sutskever's seq2seq) squeezed an entire source sentence into a single fixed-length vector. This bottleneck degraded quality on long sentences, where information from early tokens was lost. The work asks how the decoder can flexibly draw on the whole source as needed.

## Key idea / Method
- Encode the source with a bidirectional RNN, producing one hidden state (annotation) `h_j` per source token.
- At each decoding step `i`, compute a context vector as a weighted sum over annotations: `c_i = Σ_j α_ij h_j`.
- Attention weights come from a softmax over an alignment score: `α_ij = softmax(a(s_{i-1}, h_j))`, where `a` is a small feed-forward network ("additive" attention).
- The model thus learns a soft alignment between target and source words jointly with translation, end to end.

## Results
Substantially outperformed the fixed-vector baseline, especially on long sentences where the baseline's quality collapsed. Learned alignment weights matched intuitive word correspondences, giving interpretability.

## Relevance to CS336
Lecture 1 cites it as the origin of attention, the core mechanism later generalized into the Transformer's self-attention. A1 implements scaled dot-product attention inside the Transformer, the direct descendant of this additive attention.

## Links
- [Original source](https://arxiv.org/abs/1409.0473)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

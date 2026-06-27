# A Neural Probabilistic Language Model (Bengio, 2003)
> The first neural language model: a feedforward network over the last n words predicts the next, learning distributed word embeddings.

**Authors / Org:** Bengio, Ducharme, Vincent, Jauvin (U. Montréal) | **Year:** 2003 | **Lecture section:** Neural ingredients (2010s)

## Problem
Classic n-gram language models suffer from the curse of dimensionality: they treat words as discrete atoms, so they cannot generalize across similar words and need exponentially many parameters as context grows. Most word sequences are unseen at test time, forcing crude smoothing. How can a model share statistical strength across semantically related contexts?

## Key idea / Method
- Map each word to a learned, low-dimensional real-valued vector (a distributed representation / embedding) `C(w) ∈ R^m`.
- Concatenate embeddings of the previous `n-1` words and feed them through a feedforward neural net to predict the next word.
- Output is a softmax over the whole vocabulary: `P(w_t | w_{t-n+1..t-1}) = softmax(b + Wx + U·tanh(d + Hx))`.
- Embeddings `C`, hidden weights, and softmax weights are all trained jointly by maximizing log-likelihood via backprop/SGD.
- Generalization comes for free: similar words get nearby vectors, so probability mass transfers to unseen but analogous sequences.

## Results
Outperformed smoothed trigram baselines in perplexity on Brown and AP News corpora. Training was computationally heavy (the softmax dominates), but the learned embeddings captured meaningful word similarity.

## Relevance to CS336
Lecture 1 cites it as the origin of neural language modeling and distributed word embeddings — the conceptual seed for everything that follows (word2vec, RNNs, Transformers). It motivates the embedding layer and softmax output you build in A1's Transformer language model and explains why models learn representations rather than memorizing counts.

## Links
- [Original source](https://www.jmlr.org/papers/volume3/bengio03a/bengio03a.pdf)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#neural-ingredients)

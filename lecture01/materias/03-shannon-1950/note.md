# Prediction and Entropy of Printed English (Shannon, 1950)
> Shannon used human next-letter guessing to estimate the entropy of English at roughly 1 bit per character, grounding all later language-model evaluation.

**Authors / Org:** Claude Shannon (Bell Labs) | **Year:** 1950 | **Lecture section:** Pre-neural LMs

## Problem
Information theory needs the entropy of a source to bound how well it can be compressed or predicted, but natural English has long-range statistical structure that simple letter or word frequency counts cannot capture. Shannon asks: what is the true per-character information content of English text, accounting for everything a reader knows?

## Key idea / Method
- Treat a fluent human as a model of English: show them text and have them guess the next letter until correct, recording how many guesses each character takes.
- The guess-number sequence is a reversible encoding of the text, so its statistics bound the source entropy.
- Derive upper and lower bounds on entropy `H` (bits/char) from the frequency of 1st, 2nd, ... guesses.
- Letting context grow shows how predictability rises with longer history, isolating the residual uncertainty.

## Results
- Entropy of English estimated at roughly 1 bit per character (about 0.6-1.3 bits/char) when long context is used, far below the ~4.7 bits of a uniform 27-symbol alphabet.
- English is heavily redundant (~75%), so much of each character is predictable from what precedes it.

## Relevance to CS336
Lecture 1 cites it as the origin of using next-token prediction quality to measure a language model, the conceptual root of cross-entropy and perplexity used to evaluate every model in the course. The "bits per character" framing directly motivates the loss the A1 Transformer is trained and scored on, and the compression-vs-prediction view that underlies tokenization.

## Links
- [Original source](https://www.princeton.edu/~wbialek/rome/refs/shannon_51.pdf)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#pre-neural)

# Large LMs in MT (Brants, 2007)
> Scaling n-gram language models to trillions of tokens for machine translation, using a cheap "stupid backoff" smoothing that trades theoretical correctness for distributed scalability.

**Authors / Org:** Brants, Popat, Xu, Och, Dean (Google) | **Year:** 2007 | **Lecture section:** Pre-neural LMs

## Problem
Better translation quality correlates with bigger, better language models, but classic smoothing (e.g. Kneser-Ney) requires expensive normalization that is hard to distribute across many machines. The question: can you keep adding training data — into the trillions of tokens — and still serve the model efficiently?

## Key idea / Method
- Train n-gram LMs (up to 5-grams) on web-scale corpora, the largest at ~2 trillion tokens, using a distributed MapReduce-style pipeline.
- Introduce **stupid backoff**: skip normalization and use raw relative frequencies with a fixed backoff weight.
- `S(w | context) = count(context, w) / count(context)` if seen, else `0.4 * S(w | shorter context)`.
- Returns un-normalized scores (not probabilities), but is far cheaper to compute and store at scale.

## Results
Bigger data monotonically improved translation BLEU. Stupid backoff trailed Kneser-Ney only slightly at small scale, and the gap vanished as data grew — at trillions of tokens it matched far more expensive smoothing.

## Relevance to CS336
Lecture 1 cites it as the pre-neural high-water mark for "scale wins": a simple method plus enormous data beats a clever method on modest data — the thesis the rest of the course builds on. It is background motivation, not implemented in any assignment (A1-A5).

## Links
- [Original source](https://aclanthology.org/D07-1090.pdf)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#pre-neural)

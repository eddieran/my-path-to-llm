# T5 (Raffel et al., 2019)
> Reframe every NLP task as text-to-text, then study transfer-learning choices at scale with a shared encoder-decoder and the new C4 corpus.

**Authors / Org:** Raffel et al. (Google) | **Year:** 2019 | **Lecture section:** Early foundation models

## Problem
Transfer learning for NLP had exploded into a confusing mix of objectives, architectures, datasets, and fine-tuning recipes, making it hard to know what actually mattered. T5 asks: with a single unified framework and controlled experiments, which design choices drive transfer performance?

## Key idea / Method
- Cast **every** task (translation, classification, QA, summarization, regression) as text-to-text: feed a text prompt, generate text output. A task prefix (e.g. `translate English to German:`) selects behavior.
- Use a standard **encoder-decoder** Transformer rather than decoder-only or encoder-only, found to work best under their unified setup.
- Pretrain with a **span-corruption** denoising objective: mask contiguous spans, predict the dropped text.
- Introduce **C4 (Colossal Clean Crawled Corpus)**, a cleaned/filtered Common Crawl dump; heuristic **data filtering** (dedup, language/quality cleanup) is detailed in Sec 2.2.
- Run a large systematic ablation, scaling up to roughly **11B** parameters.

## Results
Treating tasks uniformly works: the largest model set state-of-the-art results across many benchmarks (GLUE, SuperGLUE, summarization, QA). The study shows scale, clean data, and the denoising objective each contribute meaningfully.

## Relevance to CS336
Lecture 1 cites T5 as an early foundation model and the origin of **C4**. Its emphasis on data filtering directly motivates **A4 (data filtering/dedup)**. The encoder-decoder choice and unified text-to-text framing also frame the architecture and tokenization discussion that A1's Transformer builds on.

## Links
- [Original source](https://arxiv.org/abs/1910.10683)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#early-foundation-models)

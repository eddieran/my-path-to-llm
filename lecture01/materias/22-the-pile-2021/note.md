# The Pile (Gao, 2021)
> An 825GB open dataset of diverse English text, built from 22 curated sources to train and benchmark general-purpose language models.

**Authors / Org:** Gao et al., EleutherAI | **Year:** 2021 | **Lecture section:** Open(-ish) models

## Problem
Most large LM pretraining corpora were proprietary or built almost entirely from web crawl, limiting reproducibility and diversity. The authors argue that mixing many high-quality, domain-specific sources improves general cross-domain ability more than scaling web text alone, and that the community needs an open, transparent corpus to study this.

## Key idea / Method
- Aggregate **22 subsets** spanning academic, web, prose, dialogue, and code: CommonCrawl (Pile-CC), PubMed, arXiv, GitHub, StackExchange, Books3, OpenWebText2, FreeLaw, USPTO, Wikipedia, and more.
- Total **~825GB** of mostly English text, deliberately weighting curated high-quality sources over raw crawl.
- Some sources are **upsampled** (e.g. higher-quality academic/book text repeated more) to set the final mixture.
- Includes documentation of composition, preprocessing, and biases for transparency.

## Results
- Models trained on the Pile show stronger cross-domain generalization than those trained on CommonCrawl-only corpora of similar size, especially on specialized domains.
- Became the de-facto open pretraining corpus, powering GPT-Neo/GPT-J/GPT-NeoX and many later open models; also used as an evaluation benchmark for per-domain perplexity.

## Relevance to CS336
Lecture 1 cites the Pile as a landmark "open(-ish)" dataset illustrating how data mixture and curation shape model quality. It motivates the data-centric thread of the course, most directly **A4 (data filtering and deduplication)**, and provides realistic text whose vocabulary and domain mix justify BPE tokenizer design choices explored in **A1**.

## Links
- [Original source](https://arxiv.org/abs/2101.00027)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

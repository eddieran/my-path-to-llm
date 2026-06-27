# BLOOM (Le Scao et al., 2022)
> An open-access 176B-parameter multilingual LLM, transparently documenting its data, training, and engineering for the research community.

**Authors / Org:** BigScience / Le Scao et al. | **Year:** 2022 | **Lecture section:** Open(-ish) models

## Problem
Large language models were dominated by closed, English-centric labs, leaving the community without an openly studyable model at scale. BigScience, a year-long collaboration of ~1000 researchers, set out to build and fully release a multilingual model plus its corpus, code, and process. The goal was reproducibility and access, not just leaderboard wins.

## Key idea / Method
- **Open by construction:** model weights, training code, and the corpus are released under a Responsible AI License, with the whole process documented publicly.
- **ROOTS corpus:** a curated ~1.6TB dataset spanning 46 natural languages and 13 programming languages; heavy emphasis on data sourcing, governance, and filtering.
- **Architecture:** decoder-only Transformer with **ALiBi** positional biases and embedding-layer-norm for training stability; trained with a byte-level BPE tokenizer sized for multilinguality.
- **Systems:** trained on the **Jean Zay** supercomputer using Megatron + DeepSpeed; **ZeRO stage 1** for optimizer-state sharding combined with tensor and pipeline parallelism.

## Results
BLOOM-176B reaches competitive zero/few-shot performance across many languages and code tasks, with gains after multitask (BLOOMZ) finetuning. Its lasting contribution is demonstrating that a frontier-scale multilingual model can be built and released transparently.

## Relevance to CS336
Lecture 1 cites BLOOM as a flagship "open(-ish)" model emphasizing data sourcing and the full open release of corpus + code. It motivates A1's tokenizer/Transformer work, A2's ZeRO/parallelism systems content, and A4's data-curation themes.

## Links
- [Original source](https://arxiv.org/abs/2211.05100)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

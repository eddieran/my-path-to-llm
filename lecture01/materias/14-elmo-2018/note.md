# ELMo (Peters, 2018)
> Deep contextualized word vectors from a pretrained biLSTM language model, used as features that boost many NLP tasks.

**Authors / Org:** Peters et al. (Allen Institute for AI) | **Year:** 2018 | **Lecture section:** Early foundation models

## Problem
Classic word embeddings (word2vec, GloVe) assign each word a single static vector, ignoring context, so "bank" means the same thing everywhere. NLP needed representations that capture word sense, syntax, and semantics as they vary across sentences, learned cheaply from unlabeled text.

## Key idea / Method
- Pretrain a **bidirectional LSTM language model** (separate forward and backward LMs) on a large text corpus.
- ELMo for a token = a learned, **task-specific weighted sum of all biLSTM layers** (plus the input embedding), not just the top layer: `ELMo_k = γ · Σ_j s_j · h_{k,j}`.
- Lower layers tend to capture syntax, higher layers capture semantics/context.
- Use these vectors as **additional input features** to existing task-specific models; the LM weights are frozen, only the mixing weights and downstream model are trained.

## Results
Adding ELMo features gave consistent, often large gains across six diverse benchmarks (question answering, textual entailment, sentiment, NER, coreference, semantic role labeling), setting new state-of-the-art results at the time.

## Relevance to CS336
Lecture 1 cites ELMo as an early foundation model: the pretrain-then-transfer recipe that preceded BERT/GPT. It establishes contextual representations and the "pretrain a language model, reuse it" paradigm the whole course builds on. Not directly implemented in any assignment, but conceptual groundwork for the Transformer LM trained in A1.

## Links
- [Original source](https://arxiv.org/abs/1802.05365)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#early-foundation-models)

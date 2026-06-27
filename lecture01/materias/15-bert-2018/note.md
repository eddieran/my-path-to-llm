# BERT (Devlin, 2018)
> Bidirectional Transformer pretrained with masked-language modeling, then fine-tuned to set state-of-the-art on a broad suite of NLP tasks.

**Authors / Org:** Devlin et al. (Google) | **Year:** 2018 | **Lecture section:** Early foundation models

## Problem
Prior pretrained language models (e.g. GPT-1, ELMo) were either unidirectional or shallowly bidirectional, so each token could not condition on both its left and right context jointly. This limits sentence- and token-level understanding tasks where full context matters. The question: can a deeply bidirectional Transformer be pretrained and then transferred to many downstream tasks with minimal task-specific architecture?

## Key idea / Method
- **Encoder-only Transformer** trained on unlabeled text, then fine-tuned end-to-end per task.
- **Masked Language Modeling (MLM):** randomly mask ~15% of input tokens and predict them, enabling deep bidirectional context (unlike left-to-right LMs). `loss = -log P(token | left + right context)`.
- **Next Sentence Prediction (NSP):** auxiliary objective predicting whether sentence B follows sentence A, to aid pair tasks.
- Uses **WordPiece** subword tokenization; special `[CLS]` and `[SEP]` tokens delimit/aggregate inputs.
- Two sizes released: BERT-Base and BERT-Large.

## Results
Achieved state-of-the-art across the GLUE benchmark, SQuAD question answering, and other tasks, with simple per-task fine-tuning. Established pretrain-then-finetune as the dominant NLP paradigm.

## Relevance to CS336
Lecture 1 cites BERT as an early foundation model marking the pretrain-finetune era. It motivates the Transformer and subword tokenization built in A1 (BPE tokenizer + Transformer). BERT itself is not implemented; the course centers on decoder-only LMs, but BERT is the historical contrast (encoder, MLM vs. autoregressive).

## Links
- [Original source](https://arxiv.org/abs/1810.04805)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#early-foundation-models)

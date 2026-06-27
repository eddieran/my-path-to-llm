# OPT (Zhang, 2022)
> Meta's open replication of GPT-3, releasing models up to 175B parameters along with code and a candid training logbook of the engineering reality.

**Authors / Org:** Zhang et al. (Meta AI) | **Year:** 2022 | **Lecture section:** Open(-ish) models

## Problem
GPT-3 demonstrated strong few-shot capabilities at 175B scale, but the model, weights, and training details were closed behind an API. The research community could not study, reproduce, or audit such large LMs. OPT aimed to give researchers full access to a comparable model and an honest record of what training one actually entails.

## Key idea / Method
- Suite of decoder-only Transformers from 125M up to 175B parameters, roughly matching GPT-3's sizes and architecture.
- Released weights (175B under a gated research license), training code, and a detailed logbook.
- Trained with `fp16` mixed precision using `FSDP` (fully sharded data parallel) combined with Megatron-style tensor parallelism.
- The logbook documents the messy reality: frequent hardware failures, loss spikes, mid-run restarts, learning-rate and optimizer adjustments, and hardware swaps.

## Results
OPT-175B reached performance broadly comparable to GPT-3 across standard NLP benchmarks while using a fraction of the carbon/compute reported for GPT-3. The transparency around failures became as influential as the model itself.

## Relevance to CS336
Lecture 1 cites OPT as an early "open(-ish)" GPT-3 replication and a vivid example of the systems pain of large-scale training. The logbook foreshadows A2 (systems: parallelism, mixed precision, FSDP/Megatron) and the practical training-loop concerns built in A1.

## Links
- [Original source](https://arxiv.org/abs/2205.01068)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

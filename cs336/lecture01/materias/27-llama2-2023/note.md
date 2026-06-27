# Llama 2 (Touvron, 2023)
> Open-weight LLM family (up to 70B, ~2T tokens) plus an RLHF-aligned chat variant, released for research and commercial use.

**Authors / Org:** Touvron et al. (Meta) | **Year:** 2023 | **Lecture section:** Open(-ish) models

## Problem
Strong LLMs were mostly closed (GPT-4, PaLM), and prior open models often lagged or carried restrictive licenses. There was also no widely available, openly documented recipe for turning a pretrained base model into a safe, helpful chat assistant. Llama 2 aims to close both the capability and the alignment gap with openly released weights.

## Key idea / Method
- Decoder-only Transformer at 7B / 13B / 70B, trained on ~2T tokens; standard Llama building blocks: RMSNorm pre-norm, RoPE positions, SwiGLU feed-forward.
- Larger models use grouped-query attention (GQA) to cut KV-cache cost at inference.
- Llama 2-Chat: supervised fine-tuning (SFT) followed by RLHF, using human preference data and rejection sampling plus PPO.
- Introduces "Ghost Attention" to keep multi-turn system instructions consistent, and trains separate helpfulness and safety reward models.

## Results
Best-in-class among open models at release; the 70B base is competitive with closed peers on many benchmarks. Llama 2-Chat is rated favorably by human evaluators for helpfulness and safety versus other open chat models.

## Relevance to CS336
Cited as a flagship "open(-ish)" model whose architecture is the template the course rebuilds. A1 implements its core components: RoPE, RMSNorm, and SwiGLU in the Transformer (plus BPE, AdamW, training loop). Its RLHF chat recipe motivates the alignment work in A5 (SFT, DPO, GRPO).

## Links
- [Original source](https://arxiv.org/abs/2307.09288)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

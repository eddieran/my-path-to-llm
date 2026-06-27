# DeepSeek-V2 / MLA (DeepSeek-AI, 2024)
> A large MoE LLM whose Multi-head Latent Attention compresses the KV cache into a low-rank latent, slashing inference memory while keeping quality.

**Authors / Org:** DeepSeek-AI | **Year:** 2024 | **Lecture section:** Open(-ish) models

## Problem
Standard multi-head attention stores a key and value vector per head per token, so the KV cache dominates memory and bandwidth at long context and large batch, capping throughput. DeepSeek-V2 asks how to shrink this cost without sacrificing the expressiveness of full multi-head attention, and how to scale an open MoE economically.

## Key idea / Method
- **Multi-head Latent Attention (MLA):** project keys/values into a small shared latent vector `c_kv = W_DKV * h`, cache only `c_kv` (plus a decoupled RoPE key), and up-project per head at compute time `k,v = W_UK c_kv, W_UV c_kv`.
- This low-rank compression cuts KV-cache size by an order of magnitude versus MHA, with quality comparable to or better than full attention.
- A decoupled RoPE path carries positional information so the latent can stay position-agnostic.
- **DeepSeekMoE:** fine-grained experts plus shared experts; only a small fraction of total parameters activate per token, making a very large model cheap to run.

## Results
Strong open-model quality at a fraction of the active compute; large reductions in KV cache and big gains in generation throughput versus a dense baseline, with competitive benchmark performance.

## Relevance to CS336
Lecture 1 cites DeepSeek-V2 in the architecture unit as the origin of MLA, the now-standard low-rank KV-cache trick for efficient attention. It motivates attention/KV-cache design choices that build on the A1 Transformer (RoPE, RMSNorm, SwiGLU) and connects to A2 systems work on memory and throughput.

## Links
- [Original source](https://arxiv.org/abs/2405.04434)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#open-models)

# CS336 — Lecture 1: Overview & Tokenization

> **Course:** Stanford CS336, *Language Modeling from Scratch* (Spring 2025) · Hashimoto & Liang
> **Lecture 1:** course overview, the landscape of LMs, and the tokenization unit
> **Primary source:** [`stanford-cs336/spring2025-lectures` → `lecture_01.py`](https://github.com/stanford-cs336/spring2025-lectures/blob/main/lecture_01.py) (an *executable lecture*) · [course site](https://stanford-cs336.github.io/spring2025/)
> **Video:** posted on [YouTube](https://www.youtube.com/@stanfordonline) (CGOE/SCPD recording)
> **This file** records the lecture and links to a structured note + local PDF for every paper it cites. Notes live in [`materias/`](./materias/) (see [index](./materias/README.md)).

---

## Contents
- [Why this course exists](#why)
- [Framing: more is different](#framing)
- [The current landscape](#landscape)
  - [Pre-neural LMs](#pre-neural)
  - [Neural ingredients (2010s)](#neural-ingredients)
  - [Early foundation models](#early-foundation-models)
  - [Scaling & the closed era](#scaling)
  - [Open(-ish) models](#open-models)
- [Course components (the 5 assignments)](#components)
  - [Architecture variants](#architecture)
  - [Training: optimizers & schedules](#training)
  - [Data](#data)
  - [Alignment](#alignment)
- [Tokenization (the technical unit)](#tokenization)
- [Full paper index](#index)

---

<a id="why"></a>
## Why this course exists

The course's thesis: **understanding via building.** Researchers have been steadily moving *up* the abstraction stack — from implementing & training their own models (≈8 yrs ago), to downloading and fine-tuning (e.g. BERT, ≈6 yrs ago), to merely prompting a proprietary model (today). Those abstractions are **leaky**, and fundamental research still requires tearing up the stack. So CS336 rebuilds the whole pipeline from scratch.

The catch — **the industrialization of LMs**: GPT‑4 reportedly ~1.8T params and ~$100M to train; xAI's Colossus cluster targeting 200K H100s; the $500B Stargate project. Frontier models are out of reach, and there are **no public details** on how they're built (see the [GPT‑4 technical report](./materias/36-gpt4-2023/note.md), which deliberately withholds architecture & data).

<a id="framing"></a>
## Framing: more is different

Building <1B-param models in class may not be representative of frontier models — behavior changes with scale:
- The attention-vs-MLP FLOPs split shifts with scale.
- **Emergence**: some capabilities appear abruptly past a scale threshold — [Emergent Abilities (Wei et al., 2022)](./materias/01-emergence-wei-2022/note.md).

What *does* transfer from this class:
- **Mechanics** (what a Transformer is, how parallelism uses GPUs) — transfers.
- **Mindset** (squeeze the hardware; take scale seriously) — transfers.
- **Intuitions** (which data/modeling choices help) — only partially transfers. Some design choices are just experimental folklore — e.g. Noam Shazeer attributing [SwiGLU](./materias/43-swiglu-shazeer-2020/note.md)'s success to "divine benevolence."

**The bitter lesson (the right reading):** algorithms *that scale* are what matter. Framed as **`accuracy = efficiency × resources`** — and efficiency matters *more* at scale (you can't afford waste). [AI and Efficiency (Hernandez & Brown, 2020)](./materias/02-ai-and-efficiency-2020/note.md) measured ~44× algorithmic efficiency gains on ImageNet (2012→2019). The course's framing question: **what is the best model you can build given a fixed compute & data budget? → maximize efficiency.**

---

<a id="landscape"></a>
## The current landscape

<a id="pre-neural"></a>
### Pre-neural LMs (before the 2010s)
- [Shannon (1950)](./materias/03-shannon-1950/note.md) — entropy of printed English; the origin of LM evaluation / perplexity.
- [Brants et al. (2007)](./materias/04-brants-2007-lm-mt/note.md) — n-gram LMs at scale (5-gram on 2T tokens) for machine translation.

<a id="neural-ingredients"></a>
### Neural ingredients (2010s)
- [Bengio et al. (2003)](./materias/05-bengio-2003-nplm/note.md) — first neural LM.
- [Sutskever et al. (2014)](./materias/06-sutskever-2014-seq2seq/note.md) — sequence-to-sequence.
- [Adam (Kingma & Ba, 2014)](./materias/07-adam-2014/note.md) — the optimizer.
- [Bahdanau et al. (2015)](./materias/08-bahdanau-2015-attention/note.md) — the attention mechanism.
- [Transformer (Vaswani et al., 2017)](./materias/09-transformer-2017/note.md) — attention is all you need.
- [Mixture of Experts (Shazeer et al., 2017)](./materias/10-moe-2017/note.md) — sparsely-gated capacity.
- Model parallelism: [GPipe (2018)](./materias/11-gpipe-2018/note.md) · [ZeRO (2019)](./materias/12-zero-2019/note.md) · [Megatron-LM (2019)](./materias/13-megatron-lm-2019/note.md).

<a id="early-foundation-models"></a>
### Early foundation models (late 2010s)
- [ELMo (2018)](./materias/14-elmo-2018/note.md) — pretrain LSTM, fine-tune for tasks.
- [BERT (2018)](./materias/15-bert-2018/note.md) — pretrain Transformer, fine-tune for tasks.
- [T5 (2019)](./materias/16-t5-2019/note.md) — everything as text-to-text; introduced C4.

<a id="scaling"></a>
### Embracing scaling, getting more closed
- [GPT-2 (2019)](./materias/17-gpt2-2019/note.md) — fluent text, first zero-shot, staged release.
- [Scaling Laws (Kaplan et al., 2020)](./materias/18-kaplan-scaling-laws-2020/note.md) — predictability of scaling.
- [GPT-3 (2020)](./materias/19-gpt3-2020/note.md) — in-context learning, closed.
- [PaLM (2022)](./materias/20-palm-2022/note.md) — massive scale (and, per Chinchilla, undertrained).
- [Chinchilla (2022)](./materias/21-chinchilla-2022/note.md) — compute-optimal scaling laws.

<a id="open-models"></a>
### Open(-ish) models
- EleutherAI: [The Pile (2021)](./materias/22-the-pile-2021/note.md) + [GPT-J (2021)](./materias/23-gpt-j-2021/note.md).
- [OPT-175B (2022)](./materias/24-opt-175b-2022/note.md) — GPT-3 replication w/ a candid logbook.
- [BLOOM (2022)](./materias/25-bloom-2022/note.md) — multilingual, data-sourcing focus.
- Meta Llama: [LLaMA (2023)](./materias/26-llama-2023/note.md) · [Llama 2 (2023)](./materias/27-llama2-2023/note.md) · [Llama 3 (2024)](./materias/28-llama3-2024/note.md).
- [Qwen2.5 (2024)](./materias/29-qwen2.5-2024/note.md).
- DeepSeek: [67B (2024)](./materias/30-deepseek-67b-2024/note.md) · [V2 / MLA (2024)](./materias/31-deepseek-v2-mla-2024/note.md) · [V3 (2024)](./materias/32-deepseek-v3-2024/note.md) · [R1 (2025)](./materias/35-deepseek-r1-2025/note.md).
- AI2 OLMo: [OLMo (2024)](./materias/33-olmo-7b-2024/note.md) · [OLMo 2 (2025)](./materias/34-olmo2-2025/note.md).

**Levels of openness:** *closed* (API only, e.g. [GPT-4](./materias/36-gpt4-2023/note.md)) → *open-weight* (weights + architecture paper, no data, e.g. [DeepSeek V3](./materias/32-deepseek-v3-2024/note.md)) → *open-source* (weights **and** data, e.g. [OLMo](./materias/33-olmo-7b-2024/note.md)).

**Today's frontier (announcements, not papers):** OpenAI [o3-mini](https://openai.com/index/openai-o3-mini/) · Anthropic [Claude 3.7 Sonnet](https://www.anthropic.com/news/claude-3-7-sonnet) · xAI [Grok 3](https://x.ai/news/grok-3) · Google [Gemini 2.5](https://blog.google/technology/google-deepmind/gemini-model-thinking-updates-march-2025/) · Meta [Llama 3.3](https://ai.meta.com/blog/meta-llama-3/) · [DeepSeek R1](./materias/35-deepseek-r1-2025/note.md) · Alibaba [Qwen2.5-Max](https://qwenlm.github.io/blog/qwen2.5-max/) · Tencent [Hunyuan-T1](https://tencent.github.io/llm.hunyuan.T1/README_EN.html).

---

<a id="components"></a>
## Course components — it's all about efficiency

Resources = data + hardware (compute, memory, bandwidth). The whole course asks: *train the best model given fixed resources.* Five assignments:

| # | Unit | Goal | You implement |
|---|------|------|---------------|
| **A1** | **Basics** | full pipeline working | BPE tokenizer, Transformer, cross-entropy, AdamW, training loop |
| **A2** | **Systems** | squeeze the hardware | fused Triton RMSNorm kernel, DDP, optimizer-state sharding |
| **A3** | **Scaling laws** | predict big from small | fit a scaling law under a FLOPs budget |
| **A4** | **Data** | choose capabilities | HTML→text, quality/harm filters, MinHash dedup |
| **A5** | **Alignment** | make it useful | SFT, DPO, GRPO |

**A1 building blocks** start from the [original Transformer](./materias/09-transformer-2017/note.md), then swap in modern variants:

<a id="architecture"></a>
### Architecture variants
- Activations: ReLU → [SwiGLU](./materias/43-swiglu-shazeer-2020/note.md).
- Positions: sinusoidal → [RoPE](./materias/44-rope-2021/note.md).
- Normalization: [LayerNorm](./materias/45-layernorm-2016/note.md) → [RMSNorm](./materias/46-rmsnorm-2019/note.md); placement: [pre- vs post-norm](./materias/47-pre-post-norm-2020/note.md).
- MLP: dense → [Mixture of Experts](./materias/10-moe-2017/note.md).
- Attention: full → sliding-window ([Mistral 7B](./materias/48-mistral-7b-2023/note.md)) / [linear attention](./materias/49-linear-attention-2020/note.md).
- Cheaper KV: [GQA](./materias/50-gqa-2023/note.md), [MLA (DeepSeek V2)](./materias/31-deepseek-v2-mla-2024/note.md).
- Beyond attention: [Hyena](./materias/51-hyena-2023/note.md) (state-space-style).

<a id="training"></a>
### Training: optimizers & schedules
- Optimizers: [Adam](./materias/07-adam-2014/note.md) → [AdamW](./materias/52-adamw-2017/note.md) (A1), plus [Muon](./materias/53-muon-2024/note.md), [SOAP](./materias/54-soap-2024/note.md).
- LR schedule: [cosine / SGDR](./materias/55-cosine-lr-sgdr-2017/note.md), [WSD](./materias/56-wsd-minicpm-2024/note.md).
- Batch size: [critical batch size](./materias/57-critical-batch-size-2018/note.md).
- Regularization (dropout, weight decay) + hyperparameter grid search.

<a id="data"></a>
### Data
"Data does not fall from the sky" — Common Crawl is *a wasteland* that needs heavy processing (transform HTML/PDF→text, filter for quality/harm, dedup via Bloom filters / MinHash). Legal angle: [Foundation Models and Fair Use (Henderson et al., 2023)](./materias/58-foundation-models-fair-use-2023/note.md). Evaluation spans perplexity, MMLU/HellaSwag/GSM8K, instruction-following (AlpacaEval/IFEval), LM-as-judge, and full systems (RAG/agents).

<a id="alignment"></a>
### Alignment
A base model is raw next-token potential; alignment makes it useful (follow instructions, set style, add safety). Two phases:
- **SFT** on (prompt, response) pairs — [LIMA](./materias/59-lima-2023/note.md): the base model already has the skills.
- **Learning from feedback** — [PPO](./materias/60-ppo-2017/note.md) + [InstructGPT](./materias/61-instruct-gpt-2022/note.md) (RLHF), [DPO](./materias/62-dpo-2023/note.md) (no reward model), [GRPO](./materias/63-grpo-deepseekmath-2024/note.md) (no value function).

---

<a id="tokenization"></a>
## Tokenization — the technical unit

> Inspired by Andrej Karpathy's [tokenization video](https://www.youtube.com/watch?v=zduSFxRajkE). Play with [tiktokenizer](https://tiktokenizer.vercel.app/?encoder=gpt2).

A **tokenizer** maps strings ↔ sequences of integer tokens (`encode` / `decode`). Key metric: **compression ratio = bytes / tokens** (higher = shorter sequences = cheaper, since attention is quadratic in length).

| Scheme | Vocab | Compression | Problem |
|--------|-------|-------------|---------|
| **Character** (`ord`/`chr`) | ~150K Unicode | modest | huge vocab; rare chars waste it |
| **Byte** (UTF-8, 0–255) | 256 | **= 1 (terrible)** | sequences far too long |
| **Word** (regex split) | unbounded | good | open vocab, rare words, UNKs |
| **BPE** | tunable | good | *learned* from corpus — the sweet spot |

**Byte-Pair Encoding** — train the tokenizer on raw text:
1. Start from the byte sequence (vocab = 256 bytes).
2. Count adjacent token pairs; **merge the most frequent pair** into a new token; repeat `num_merges` times.
3. `encode` applies the learned merges; `decode` maps indices→bytes→string.

History: BPE was introduced by [Philip Gage (1994)](./materias/37-bpe-gage-1994/note.md) for compression, adapted to NLP by [Sennrich et al. (2016)](./materias/38-sennrich-2016-bpe-nmt/note.md), then used by [GPT-2](./materias/17-gpt2-2019/note.md) (run on regex pre-tokenized segments). **In A1** you go further: only loop over merges that matter, preserve special tokens (`<|endoftext|>`), use the GPT-2 pre-tokenization regex, and make it fast.

**Tokenizer-free future?** Operate directly on bytes: [ByT5](./materias/39-byt5-2021/note.md), [MegaByte](./materias/40-megabyte-2023/note.md), [BLT](./materias/41-blt-2024/note.md), [T-FREE](./materias/42-tfree-2024/note.md). Promising, but not yet scaled to the frontier — so tokenization remains "a necessary evil."

**Lecture takeaways:** tokenizer = strings ↔ tokens; char/byte/word schemes are all suboptimal; BPE is an effective corpus-statistics heuristic; one day maybe we'll just use bytes.

> *Next lecture:* PyTorch building blocks & resource accounting.

---

<a id="index"></a>
## Full paper index

All 63 cited materials, with a structured note + local copy, are catalogued in **[`materias/README.md`](./materias/README.md)**.

# CS336 Lecture 1 — Paper Materials (`materias/`)

Structured study notes + local copies for every paper/resource cited in **[CS336 Lecture 1: Overview & Tokenization](../lecture-notes.md)**.

**63 materials** · each folder has a `note.md` (Problem / Key idea / Results / Relevance to CS336 / Links) and a local `paper.pdf` (or `source.html` for blog/web articles).

> PDFs/HTML are git-ignored by default (see `.gitignore`) to keep the repo light — the notes are tracked. Re-download anytime with `scratchpad/gen_download.py`, or delete `.gitignore` to commit them.

| # | Paper | Year | Note | Source |
|---|-------|------|------|--------|
| | **Framing: more is different** | | | |
| 1 | Emergent Abilities of Large Language Models — *Wei et al.* | 2022 | [note](./01-emergence-wei-2022/note.md) | [orig](https://arxiv.org/abs/2206.07682) · [PDF](./01-emergence-wei-2022/paper.pdf) |
| 2 | AI and Efficiency — *Hernandez & Brown* | 2020 | [note](./02-ai-and-efficiency-2020/note.md) | [orig](https://arxiv.org/abs/2005.04305) · [PDF](./02-ai-and-efficiency-2020/paper.pdf) |
| | **Pre-neural LMs** | | | |
| 3 | Prediction and Entropy of Printed English — *Claude Shannon* | 1950 | [note](./03-shannon-1950/note.md) | [orig](https://www.princeton.edu/~wbialek/rome/refs/shannon_51.pdf) · [PDF](./03-shannon-1950/paper.pdf) |
| 4 | Large Language Models in Machine Translation — *Brants et al.* | 2007 | [note](./04-brants-2007-lm-mt/note.md) | [orig](https://aclanthology.org/D07-1090.pdf) · [PDF](./04-brants-2007-lm-mt/paper.pdf) |
| | **Neural ingredients (2010s)** | | | |
| 5 | A Neural Probabilistic Language Model — *Bengio et al.* | 2003 | [note](./05-bengio-2003-nplm/note.md) | [orig](https://www.jmlr.org/papers/volume3/bengio03a/bengio03a.pdf) · [PDF](./05-bengio-2003-nplm/paper.pdf) |
| 6 | Sequence to Sequence Learning with Neural Networks — *Sutskever et al.* | 2014 | [note](./06-sutskever-2014-seq2seq/note.md) | [orig](https://arxiv.org/abs/1409.3215) · [PDF](./06-sutskever-2014-seq2seq/paper.pdf) |
| 7 | Adam: A Method for Stochastic Optimization — *Kingma & Ba* | 2014 | [note](./07-adam-2014/note.md) | [orig](https://arxiv.org/abs/1412.6980) · [PDF](./07-adam-2014/paper.pdf) |
| 8 | Neural Machine Translation by Jointly Learning to Align and Translate — *Bahdanau et al.* | 2015 | [note](./08-bahdanau-2015-attention/note.md) | [orig](https://arxiv.org/abs/1409.0473) · [PDF](./08-bahdanau-2015-attention/paper.pdf) |
| 9 | Attention Is All You Need — *Vaswani et al.* | 2017 | [note](./09-transformer-2017/note.md) | [orig](https://arxiv.org/abs/1706.03762) · [PDF](./09-transformer-2017/paper.pdf) |
| 10 | Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer — *Shazeer et al.* | 2017 | [note](./10-moe-2017/note.md) | [orig](https://arxiv.org/abs/1701.06538) · [PDF](./10-moe-2017/paper.pdf) |
| 11 | GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism — *Huang et al.* | 2018 | [note](./11-gpipe-2018/note.md) | [orig](https://arxiv.org/abs/1811.06965) · [PDF](./11-gpipe-2018/paper.pdf) |
| 12 | ZeRO: Memory Optimizations Toward Training Trillion Parameter Models — *Rajbhandari et al.* | 2019 | [note](./12-zero-2019/note.md) | [orig](https://arxiv.org/abs/1910.02054) · [PDF](./12-zero-2019/paper.pdf) |
| 13 | Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism — *Shoeybi et al.* | 2019 | [note](./13-megatron-lm-2019/note.md) | [orig](https://arxiv.org/abs/1909.08053) · [PDF](./13-megatron-lm-2019/paper.pdf) |
| | **Early foundation models** | | | |
| 14 | Deep Contextualized Word Representations (ELMo) — *Peters et al.* | 2018 | [note](./14-elmo-2018/note.md) | [orig](https://arxiv.org/abs/1802.05365) · [PDF](./14-elmo-2018/paper.pdf) |
| 15 | BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding — *Devlin et al.* | 2018 | [note](./15-bert-2018/note.md) | [orig](https://arxiv.org/abs/1810.04805) · [PDF](./15-bert-2018/paper.pdf) |
| 16 | Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (T5) — *Raffel et al.* | 2019 | [note](./16-t5-2019/note.md) | [orig](https://arxiv.org/abs/1910.10683) · [PDF](./16-t5-2019/paper.pdf) |
| | **Scaling & the closed era** | | | |
| 17 | Language Models are Unsupervised Multitask Learners (GPT-2) — *Radford et al.* | 2019 | [note](./17-gpt2-2019/note.md) | [orig](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) · [PDF](./17-gpt2-2019/paper.pdf) |
| 18 | Scaling Laws for Neural Language Models — *Kaplan et al.* | 2020 | [note](./18-kaplan-scaling-laws-2020/note.md) | [orig](https://arxiv.org/abs/2001.08361) · [PDF](./18-kaplan-scaling-laws-2020/paper.pdf) |
| 19 | Language Models are Few-Shot Learners (GPT-3) — *Brown et al.* | 2020 | [note](./19-gpt3-2020/note.md) | [orig](https://arxiv.org/abs/2005.14165) · [PDF](./19-gpt3-2020/paper.pdf) |
| 20 | PaLM: Scaling Language Modeling with Pathways — *Chowdhery et al.* | 2022 | [note](./20-palm-2022/note.md) | [orig](https://arxiv.org/abs/2204.02311) · [PDF](./20-palm-2022/paper.pdf) |
| 21 | Training Compute-Optimal Large Language Models (Chinchilla) — *Hoffmann et al.* | 2022 | [note](./21-chinchilla-2022/note.md) | [orig](https://arxiv.org/abs/2203.15556) · [PDF](./21-chinchilla-2022/paper.pdf) |
| | **Open(-ish) models** | | | |
| 22 | The Pile: An 800GB Dataset of Diverse Text for Language Modeling — *Gao et al.* | 2021 | [note](./22-the-pile-2021/note.md) | [orig](https://arxiv.org/abs/2101.00027) · [PDF](./22-the-pile-2021/paper.pdf) |
| 23 | GPT-J-6B — *Wang & Komatsuzaki* | 2021 | [note](./23-gpt-j-2021/note.md) | [orig](https://arankomatsuzaki.wordpress.com/2021/06/04/gpt-j/) · [HTML](./23-gpt-j-2021/source.html) |
| 24 | OPT: Open Pre-trained Transformer Language Models — *Zhang et al.* | 2022 | [note](./24-opt-175b-2022/note.md) | [orig](https://arxiv.org/abs/2205.01068) · [PDF](./24-opt-175b-2022/paper.pdf) |
| 25 | BLOOM: A 176B-Parameter Open-Access Multilingual Language Model — *BigScience / Le Scao et al.* | 2022 | [note](./25-bloom-2022/note.md) | [orig](https://arxiv.org/abs/2211.05100) · [PDF](./25-bloom-2022/paper.pdf) |
| 26 | LLaMA: Open and Efficient Foundation Language Models — *Touvron et al.* | 2023 | [note](./26-llama-2023/note.md) | [orig](https://arxiv.org/abs/2302.13971) · [PDF](./26-llama-2023/paper.pdf) |
| 27 | Llama 2: Open Foundation and Fine-Tuned Chat Models — *Touvron et al.* | 2023 | [note](./27-llama2-2023/note.md) | [orig](https://arxiv.org/abs/2307.09288) · [PDF](./27-llama2-2023/paper.pdf) |
| 28 | The Llama 3 Herd of Models — *Llama 3 team (Dubey et al.)* | 2024 | [note](./28-llama3-2024/note.md) | [orig](https://arxiv.org/abs/2407.21783) · [PDF](./28-llama3-2024/paper.pdf) |
| 29 | Qwen2.5 Technical Report — *Qwen Team* | 2024 | [note](./29-qwen2.5-2024/note.md) | [orig](https://arxiv.org/abs/2412.15115) · [PDF](./29-qwen2.5-2024/paper.pdf) |
| 30 | DeepSeek LLM: Scaling Open-Source Language Models with Longtermism — *DeepSeek-AI* | 2024 | [note](./30-deepseek-67b-2024/note.md) | [orig](https://arxiv.org/abs/2401.02954) · [PDF](./30-deepseek-67b-2024/paper.pdf) |
| 31 | DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model — *DeepSeek-AI* | 2024 | [note](./31-deepseek-v2-mla-2024/note.md) | [orig](https://arxiv.org/abs/2405.04434) · [PDF](./31-deepseek-v2-mla-2024/paper.pdf) |
| 32 | DeepSeek-V3 Technical Report — *DeepSeek-AI* | 2024 | [note](./32-deepseek-v3-2024/note.md) | [orig](https://arxiv.org/abs/2412.19437) · [PDF](./32-deepseek-v3-2024/paper.pdf) |
| 33 | OLMo: Accelerating the Science of Language Models — *Groeneveld et al.* | 2024 | [note](./33-olmo-7b-2024/note.md) | [orig](https://arxiv.org/abs/2402.00838) · [PDF](./33-olmo-7b-2024/paper.pdf) |
| 34 | OLMo 2 — *OLMo Team* | 2025 | [note](./34-olmo2-2025/note.md) | [orig](https://arxiv.org/abs/2501.00656) · [PDF](./34-olmo2-2025/paper.pdf) |
| 35 | DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning — *DeepSeek-AI* | 2025 | [note](./35-deepseek-r1-2025/note.md) | [orig](https://arxiv.org/abs/2501.12948) · [PDF](./35-deepseek-r1-2025/paper.pdf) |
| 36 | GPT-4 Technical Report — *OpenAI* | 2023 | [note](./36-gpt4-2023/note.md) | [orig](https://arxiv.org/abs/2303.08774) · [PDF](./36-gpt4-2023/paper.pdf) |
| | **Tokenization** | | | |
| 37 | A New Algorithm for Data Compression (original BPE) — *Philip Gage* | 1994 | [note](./37-bpe-gage-1994/note.md) | [orig](http://www.pennelynn.com/Documents/CUJ/HTML/94HTML/19940045.HTM) · [HTML](./37-bpe-gage-1994/source.html) |
| 38 | Neural Machine Translation of Rare Words with Subword Units — *Sennrich et al.* | 2016 | [note](./38-sennrich-2016-bpe-nmt/note.md) | [orig](https://arxiv.org/abs/1508.07909) · [PDF](./38-sennrich-2016-bpe-nmt/paper.pdf) |
| 39 | ByT5: Towards a Token-Free Future with Pre-trained Byte-to-Byte Models — *Xue et al.* | 2021 | [note](./39-byt5-2021/note.md) | [orig](https://arxiv.org/abs/2105.13626) · [PDF](./39-byt5-2021/paper.pdf) |
| 40 | MEGABYTE: Predicting Million-byte Sequences with Multiscale Transformers — *Yu et al.* | 2023 | [note](./40-megabyte-2023/note.md) | [orig](https://arxiv.org/abs/2305.07185) · [PDF](./40-megabyte-2023/paper.pdf) |
| 41 | Byte Latent Transformer: Patches Scale Better Than Tokens (BLT) — *Pagnoni et al.* | 2024 | [note](./41-blt-2024/note.md) | [orig](https://arxiv.org/abs/2412.09871) · [PDF](./41-blt-2024/paper.pdf) |
| 42 | T-FREE: Subword Tokenizer-Free Generative LLMs via Sparse Representations — *Deiseroth et al.* | 2024 | [note](./42-tfree-2024/note.md) | [orig](https://arxiv.org/abs/2406.19223) · [PDF](./42-tfree-2024/paper.pdf) |
| | **Architecture variants** | | | |
| 43 | GLU Variants Improve Transformer (SwiGLU) — *Noam Shazeer* | 2020 | [note](./43-swiglu-shazeer-2020/note.md) | [orig](https://arxiv.org/abs/2002.05202) · [PDF](./43-swiglu-shazeer-2020/paper.pdf) |
| 44 | RoFormer: Enhanced Transformer with Rotary Position Embedding (RoPE) — *Su et al.* | 2021 | [note](./44-rope-2021/note.md) | [orig](https://arxiv.org/abs/2104.09864) · [PDF](./44-rope-2021/paper.pdf) |
| 45 | Layer Normalization — *Ba et al.* | 2016 | [note](./45-layernorm-2016/note.md) | [orig](https://arxiv.org/abs/1607.06450) · [PDF](./45-layernorm-2016/paper.pdf) |
| 46 | Root Mean Square Layer Normalization (RMSNorm) — *Zhang & Sennrich* | 2019 | [note](./46-rmsnorm-2019/note.md) | [orig](https://arxiv.org/abs/1910.07467) · [PDF](./46-rmsnorm-2019/paper.pdf) |
| 47 | On Layer Normalization in the Transformer Architecture — *Xiong et al.* | 2020 | [note](./47-pre-post-norm-2020/note.md) | [orig](https://arxiv.org/abs/2002.04745) · [PDF](./47-pre-post-norm-2020/paper.pdf) |
| 48 | Mistral 7B — *Jiang et al.* | 2023 | [note](./48-mistral-7b-2023/note.md) | [orig](https://arxiv.org/abs/2310.06825) · [PDF](./48-mistral-7b-2023/paper.pdf) |
| 49 | Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention — *Katharopoulos et al.* | 2020 | [note](./49-linear-attention-2020/note.md) | [orig](https://arxiv.org/abs/2006.16236) · [PDF](./49-linear-attention-2020/paper.pdf) |
| 50 | GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints — *Ainslie et al.* | 2023 | [note](./50-gqa-2023/note.md) | [orig](https://arxiv.org/abs/2305.13245) · [PDF](./50-gqa-2023/paper.pdf) |
| 51 | Hyena Hierarchy: Towards Larger Convolutional Language Models — *Poli et al.* | 2023 | [note](./51-hyena-2023/note.md) | [orig](https://arxiv.org/abs/2302.10866) · [PDF](./51-hyena-2023/paper.pdf) |
| | **Training: optimizers & schedules** | | | |
| 52 | Decoupled Weight Decay Regularization (AdamW) — *Loshchilov & Hutter* | 2017 | [note](./52-adamw-2017/note.md) | [orig](https://arxiv.org/abs/1711.05101) · [PDF](./52-adamw-2017/paper.pdf) |
| 53 | Muon: An Optimizer for the Hidden Layers of Neural Networks — *Keller Jordan* | 2024 | [note](./53-muon-2024/note.md) | [orig](https://kellerjordan.github.io/posts/muon/) · [HTML](./53-muon-2024/source.html) |
| 54 | SOAP: Improving and Stabilizing Shampoo using Adam — *Vyas et al.* | 2024 | [note](./54-soap-2024/note.md) | [orig](https://arxiv.org/abs/2409.11321) · [PDF](./54-soap-2024/paper.pdf) |
| 55 | SGDR: Stochastic Gradient Descent with Warm Restarts (cosine schedule) — *Loshchilov & Hutter* | 2017 | [note](./55-cosine-lr-sgdr-2017/note.md) | [orig](https://arxiv.org/abs/1608.03983) · [PDF](./55-cosine-lr-sgdr-2017/paper.pdf) |
| 56 | MiniCPM: Warmup-Stable-Decay learning-rate schedule — *Hu et al.* | 2024 | [note](./56-wsd-minicpm-2024/note.md) | [orig](https://arxiv.org/abs/2404.06395) · [PDF](./56-wsd-minicpm-2024/paper.pdf) |
| 57 | An Empirical Model of Large-Batch Training — *McCandlish et al.* | 2018 | [note](./57-critical-batch-size-2018/note.md) | [orig](https://arxiv.org/abs/1812.06162) · [PDF](./57-critical-batch-size-2018/paper.pdf) |
| | **Data** | | | |
| 58 | Foundation Models and Fair Use — *Henderson et al.* | 2023 | [note](./58-foundation-models-fair-use-2023/note.md) | [orig](https://arxiv.org/abs/2303.15715) · [PDF](./58-foundation-models-fair-use-2023/paper.pdf) |
| | **Alignment** | | | |
| 59 | LIMA: Less Is More for Alignment — *Zhou et al.* | 2023 | [note](./59-lima-2023/note.md) | [orig](https://arxiv.org/abs/2305.11206) · [PDF](./59-lima-2023/paper.pdf) |
| 60 | Proximal Policy Optimization Algorithms — *Schulman et al.* | 2017 | [note](./60-ppo-2017/note.md) | [orig](https://arxiv.org/abs/1707.06347) · [PDF](./60-ppo-2017/paper.pdf) |
| 61 | Training Language Models to Follow Instructions with Human Feedback (InstructGPT) — *Ouyang et al.* | 2022 | [note](./61-instruct-gpt-2022/note.md) | [orig](https://arxiv.org/abs/2203.02155) · [PDF](./61-instruct-gpt-2022/paper.pdf) |
| 62 | Direct Preference Optimization: Your Language Model is Secretly a Reward Model (DPO) — *Rafailov et al.* | 2023 | [note](./62-dpo-2023/note.md) | [orig](https://arxiv.org/abs/2305.18290) · [PDF](./62-dpo-2023/paper.pdf) |
| 63 | DeepSeekMath: Pushing the Limits of Mathematical Reasoning (GRPO) — *Shao et al.* | 2024 | [note](./63-grpo-deepseekmath-2024/note.md) | [orig](https://arxiv.org/abs/2402.03300) · [PDF](./63-grpo-deepseekmath-2024/paper.pdf) |

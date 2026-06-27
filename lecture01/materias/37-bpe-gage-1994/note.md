# Byte Pair Encoding (Gage, 1994)
> A simple data-compression scheme that repeatedly replaces the most frequent adjacent byte pair with an unused byte, building a table of substitutions.

**Authors / Org:** Philip Gage (The C Users Journal) | **Year:** 1994 | **Lecture section:** Tokenization

## Problem
General-purpose compressors (e.g., LZ-family) can be slow to decode or memory-heavy. Gage sought a fast, simple compression method with very cheap decompression and a small, easy-to-implement footprint, suitable for embedded or speed-sensitive use.

## Key idea / Method
- Treat data as a sequence of bytes; repeatedly find the most frequent pair of adjacent symbols.
- Replace every occurrence of that pair with a single unused byte, recording the rule in a table: `Z := XY`.
- Repeat greedily until no free byte codes remain or no pair repeats.
- Decompression just expands the table substitutions in reverse — fast and lossless.
- The learned merge table is the "vocabulary"; it grows from raw bytes to multi-byte units.

## Results
Demonstrated a practical, fast compressor with extremely cheap decompression and a compact implementation. Compression ratios were modest versus best-in-class methods, but the simplicity and decode speed were the selling points.

## Relevance to CS336
Lecture 1 cites this as the origin of BPE, later adapted by Sennrich et al. (2016) for subword NLP tokenization. Modern LLM tokenizers (GPT-2 byte-level BPE) descend directly from it. Implemented in **A1** as the BPE tokenizer you train and use to feed the Transformer.

## Links
- [Original source](http://www.pennelynn.com/Documents/CUJ/HTML/94HTML/19940045.HTM)
- [Local snapshot](./source.html)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#tokenization)

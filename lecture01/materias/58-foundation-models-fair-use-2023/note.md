# Foundation Models and Fair Use (Henderson, 2023)
> A legal-technical analysis of when training and deploying foundation models on copyrighted data is shielded by U.S. fair use, and the technical mitigations needed to keep it that way.

**Authors / Org:** Henderson et al. (Stanford) | **Year:** 2023 | **Lecture section:** Data

## Problem
Foundation models are trained on web-scale corpora that include copyrighted text, code, and images. U.S. fair use doctrine is the main legal shield for this practice, but it is uncertain and case-specific. The paper asks: when does training and generation actually qualify as fair use, and what should developers do to stay on the right side of the line?

## Key idea / Method
- Maps foundation-model training and output to the four statutory fair-use factors (purpose/transformativeness, nature of the work, amount used, market effect).
- Argues fair use is not guaranteed: models that regurgitate near-verbatim copies or substitute for the original market are at risk.
- Proposes pairing legal analysis with technical mitigations: deduplication, output filtering, memorization/extraction testing, and provenance tracking.
- Calls for co-evolving law and ML practice rather than treating fair use as a fixed safe harbor.

## Results
A qualitative framework, not benchmarks: it shows fair use covers some but not all model behavior, and that data curation plus output-side safeguards materially reduce legal exposure.

## Relevance to CS336
Cited in the Data section to motivate why data curation matters beyond quality. It frames the legal stakes behind the filtering and deduplication work done in A4 (data filtering/dedup).

## Links
- [Original source](https://arxiv.org/abs/2303.15715)
- [Local PDF](./paper.pdf)
- Back to lecture: [CS336 Lecture 1 notes](../../lecture-notes.md#data)

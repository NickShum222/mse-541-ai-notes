---
tags:
  - concept
aliases:
  - Length Normalization
  - Pivoted Length Normalization
  - Scope Hypothesis
  - Verbosity Hypothesis
---

# Document Length Normalization

## Core Idea

Long documents score higher for reasons unrelated to relevance, so scores are adjusted for length. The hard part is deciding *how much* to adjust, because some long documents really are more useful.

## Why Normalize?

Long documents naturally tend to:

1. Contain more query terms.
2. Have higher term frequencies.

Without normalization, longer documents receive higher scores simply because they contain more text.

## Three Generations of the Idea

**1. Vector length normalization.** Divide by the document vector length $\lvert D \rvert$, as in [[Cosine Similarity]] and the [[TF-IDF Ranking Function]]. This tries to remove length bias completely.

**2. Pivoted length normalization.** Research found that longer documents were actually **more likely to be judged relevant** in early TREC collections. Full normalization therefore over-corrects. Pivoted normalization lets longer documents retain some advantage.

**3. BM25's parameter $b$.** [[BM25]] includes a parameter that controls how strongly length affects the score.

Length normalization should reduce unfair advantages without ignoring cases where longer documents are genuinely more valuable.

## Why Are Some Documents Longer?

BM25 considers two competing explanations.

**Scope hypothesis**

- Longer documents contain more information.
- The additional length is genuinely useful content.
- Heavy normalization would unfairly penalize them.

**Verbosity hypothesis**

- Longer documents may simply repeat information.
- Additional length does not mean more useful content.
- Length normalization is appropriate.

Real documents show both effects.

## Mathematical Formulation

BM25 blends the two hypotheses with a length factor:

$$
B=(1-b)+b\frac{dl}{avdl}
$$

- $dl$: document length (total token occurrences)
- $avdl$: average document length
- $b \in [0,1]$: how much normalization to apply

| Value | Interpretation |
| --- | --- |
| $b=0$ | $B=1$: no length normalization (pure scope) |
| $b=1$ | $B=\frac{dl}{avdl}$: full normalization by relative length (pure verbosity) |
| $b=0.75$ | Partial normalization (common default) |

Term frequency is normalized by $B$:

$$
tf'=\frac{tf}{B}
$$

Applying saturation to the normalized frequency:

$$
\frac{tf'}{k_1+tf'} = \frac{tf}{k_1B+tf}
$$

Since $K=k_1B$, this is exactly the TF component of [[BM25]]. Length normalization and [[Term Frequency Saturation]] are fused into a single term.

## Intuition

$B$ is 1 for a document of average length, above 1 for a longer one, below 1 for a shorter one. Dividing $tf$ by $B$ converts "3 occurrences" into "3 occurrences, relative to how much text there was to put them in". Three mentions in a short document are stronger evidence than three in a long one.

## Connections

- Length returns as a hard limit rather than a bias in neural models: [[BERT]] accepts at most 512 tokens, so long documents are chunked and scored by their best passage, see [[Cross-Encoders#Handling Long Documents]].

## Source

- [[Lecture Notes#Ranking: Vector Space Model and TF-IDF#Document Length Normalization]]
- [[Lecture Notes#Pivoted Length Normalization]]
- [[Lecture Notes#BM25 Ranking and Efficient Retrieval with Inverted Indexes#Document Length Normalization]]

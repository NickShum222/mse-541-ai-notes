---
tags:
  - concept
aliases:
  - TF Saturation
  - Saturation
---

# Term Frequency Saturation

## Core Idea

Each additional occurrence of a query term in a document should add less to the score than the one before, and the total contribution should have a ceiling. [[BM25]] achieves this with:

$$
TF(f_i)=\frac{f_i}{K+f_i}
$$

![[Pasted image 20261115185618.png]]

## Why Saturation?

Without it, a document repeating a query term hundreds of times could receive an excessively high score.

BM25 assumes:

- The first few occurrences provide strong evidence of relevance.
- Additional occurrences provide progressively less information.
- Eventually, repeating the term contributes almost no additional value.

## Intuition

$\frac{f}{K+f}$ starts at 0, rises quickly, and approaches 1 but never reaches it. $K$ is the term frequency at which the function reaches one half, so a smaller $K$ means faster saturation.

Because every term's TF part is capped below 1, no single term can swamp the others. With $K = 1.2$ and equally rare terms, a document containing two query terms twice each gets $2 \times \frac{2}{3.2} = 1.25$, while a document containing one of them fifty times gets only $\frac{50}{51.2} = 0.98$. Coverage of the query tends to beat repetition.

Compare the $1 + \ln f$ scaling in the [[TF-IDF Ranking Function]]: it also flattens, but has no upper limit.

> [!note]- Supplementary
> The half-point reading of $K$ and the "coverage beats repetition" consequence are not stated in the lecture notes. They follow from the formula.

## Effect of Document Length

$K$ is not a constant. It depends on document length through $K = k_1\left((1-b) + b\frac{dl}{avdl}\right)$, see [[Document Length Normalization]].

Lecture example:

- Document A: 250 tokens.
- Document B: 500 tokens.
- Document C: 1,000 tokens.
- Average document length: 500 tokens.

For the same term frequency:

$$
TF_A > TF_B > TF_C
$$

A term appearing three times in a short document is stronger evidence that the document is about that term than three occurrences in a much longer document.

> [!note]- Supplementary
> Numbers for the lecture example, computed with the default $k_1 = 1.2$, $b = 0.75$ and $f = 3$ (not in the notes):
>
> | Document | $dl/avdl$ | $K$ | $\frac{3}{K+3}$ |
> | --- | --- | --- | --- |
> | A | 0.5 | 0.75 | 0.80 |
> | B | 1.0 | 1.20 | 0.71 |
> | C | 2.0 | 2.10 | 0.59 |

## Source

- [[Lecture Notes#Term Frequency Saturation]]

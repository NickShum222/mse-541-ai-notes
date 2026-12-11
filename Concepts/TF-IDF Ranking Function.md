---
tags:
  - concept
aliases:
  - TF-IDF Ranking
  - Vector Space Model in Practice
---

# TF-IDF Ranking Function

## Core Idea

The [[Vector Space Model]] made concrete. The query vector is weighted by IDF, the document vector by log-scaled TF, and the score is their length-normalized dot product, i.e. their [[Cosine Similarity]].

- **Query vector**: uses IDF to represent term importance.
- **Document vector**: uses TF to represent how strongly the document is associated with each term.

## Mathematical Formulation

$$
score(Q,D) = \frac{1}{\lvert Q \rvert } \frac{1}{\lvert D \rvert } \sum_{i \in Q \cap D}(1 + \ln f_{i})\ln\left( 1 + \frac{N}{n_{i}} \right)
$$

- $f_{i}$: frequency of term $i$ in document $D$
- $N$: total number of documents
- $n_{i}$: number of documents containing term $i$
- $\lvert Q \rvert, \lvert D \rvert$: query and document vector lengths

**TF component**

$$
TF = 1 + \ln f_{i}
$$

- Logarithmic scaling instead of raw frequency.
- Computed only for terms present in the document.

**IDF component**

$$
IDF = \ln\left( 1+ \frac{N}{n_{i}} \right)
$$

- Gives greater weight to terms appearing in fewer documents.

**Document vector length**

$$
\lvert D \rvert = \sqrt{ \sum_{i \in D}(1 + \ln f_{i})^2 }
$$

## Key Details

**Only terms in $Q \cap D$ are scored.**

- Terms absent from the query or the document contribute nothing.
- This avoids computing $\ln 0$ for missing terms.
- It is implemented efficiently with an [[Inverted Index]].

**Length normalization.**

- Dividing by $\lvert D \rvert$ reduces bias toward longer documents.
- $\lvert Q \rvert$ can be omitted: it is constant across all documents for a given query, so dropping it does not change the ranking.

Note that $\lvert D \rvert$ sums over *all* terms of the document, not just query terms, so it must be precomputed at indexing time.

> [!note]- Supplementary
> The remark about precomputing $\lvert D \rvert$ is an implementation consequence, not stated in the lecture notes.

## Intuition

The log on TF already hints at the idea BM25 makes explicit: the tenth occurrence of a term matters less than the first. With $1 + \ln f$, going from 1 to 10 occurrences raises the weight from 1 to about 3.3, not to 10. But the log keeps growing without limit, whereas [[Term Frequency Saturation]] in BM25 has a ceiling.

## Limitations That Lead to BM25

- TF grows without bound.
- Normalizing by vector length assumes long documents deserve no advantage, which early TREC data contradicted. See [[Document Length Normalization]].

[[BM25]] improves on TF-IDF through term frequency saturation and better document length normalization.

## Connections

- This is one instance of [[Ranking as a Dot Product]], with $g_i(Q)$ = IDF and $f_i(D)$ = normalized log TF.

## Source

- [[Lecture Notes#Vector Space Model in Practice: TF-IDF]]
- [[Lecture Notes#From TF-IDF to BM25]]

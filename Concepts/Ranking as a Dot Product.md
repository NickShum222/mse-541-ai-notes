---
tags:
  - concept
aliases:
  - Core Idea of Ranking
  - Encode Score Rank
---

# Ranking as a Dot Product

## Core Idea

Almost every ranker in the course does the same three things:

1. **Encode**: represent the query and the documents using the same set of features, each with a weight.
2. **Score**: compute the dot product of their feature vectors.
3. **Rank**: sort documents by decreasing score.

$$
score(Q,D) = \sum_{i}g_{i}(Q) \times f_{i}(D)
$$

- $g_{i}(Q)$: weight of feature $i$ in query $Q$
- $f_{i}(D)$: weight of feature $i$ in document $D$

> [!warning] Source note
> The lecture notes define $f_{i}(D)$ as the weight of feature $i$ "in query $D$". From context this should read "in document $D$".

## Intuition

- A feature with zero weight in the query contributes nothing.
- Large positive weights in both vectors increase the score.
- More agreement between query and document features generally means a higher score.

**The main challenge is designing the features and weights, not computing the dot product.** The history of ranking is a history of better answers to "what are the features and how are they weighted?"

## One Formula, Many Rankers

| Ranker | Features | Query weight $g_i$ | Document weight $f_i$ |
| --- | --- | --- | --- |
| [[Coordinate Level Matching]] | Terms | 1 if present | 1 if present |
| [[TF-IDF Ranking Function]] | Terms | IDF | Log-scaled TF, length-normalized |
| [[BM25]] | Terms | IDF | Saturating, length-normalized TF |
| [[Bi-Encoders and Dense Retrieval\|Bi-encoder]] | Learned dense dimensions | Query embedding | Document embedding |

> [!note]- Supplementary
> This table is a synthesis across lectures. Each row's content comes from the corresponding lecture; placing them side by side is not in the source.

The first three use one feature per vocabulary term, so the vectors are **sparse** and the sum only needs terms in $Q \cap D$. That is what makes the [[Inverted Index]] and [[Document-at-a-Time and Term-at-a-Time Scoring]] possible. The last uses learned features that are mostly nonzero, so it needs a different search structure.

[[Cross-Encoders]] are the notable exception: they do not encode query and document separately, so their score is not a dot product and nothing about the document can be precomputed.

## Connections

- The idea of weights and vectors is introduced in [[Automatic Indexing]] and formalized in the [[Vector Space Model]].
- Feedback methods such as the [[Rocchio Formula]] and [[RM3]] change the query weights $g_i(Q)$.

## Source

- [[Lecture Notes#Core Idea of Ranking]]

---
tags:
  - concept
aliases:
  - Vector-Space View of RM3
  - Document Expansion
---

# Matrix View of RM3

## Core Idea

In its pure form (no mixing with the original query, no truncation), [[RM3]] is three matrix multiplications. They combine into one equation, which shows that query expansion, word similarity, and document similarity are all the same process.

## Mathematical Formulation

| Symbol | Meaning | Size |
| --- | --- | --- |
| $C$ | The collection; row $i$ is document $d_i$ | $D \times V$ |
| $Q$ | The query | $V \times 1$ |
| $R$ | Results: one score per document | $D \times 1$ |

1. $CQ = R$: score every document. Each entry is $d_i \cdot Q$.
2. $C^T R = Q'$: mix **all** documents, weighted by their scores, into a new query.
3. $CQ' = R'$: score again for the final results.

Substituting gives one equation:

$$
R' = C\,C^T C\,Q
$$

> [!warning] Source note
> Symbols are reused across lectures. Here $R$ is the score vector and $D$ the number of documents. In [[RM3]], $R(w)$ is the feedback model and $D$ a document. In the [[Rocchio Formula]], $R_i$ is a relevant document.

## One Equation, Four Readings

| Grouping | Size | Meaning |
| --- | --- | --- |
| $(C^T C\,Q)$ | $V \times 1$ | **Query expansion**: the new query $Q'$ |
| $(C^T C)$ | $V \times V$ | **Word similarity**: a [[Distributional Hypothesis and Co-occurrence Matrices\|co-occurrence matrix]] when entries are occurrences |
| $(C\,C^T)$ | $D \times D$ | **Document similarity** |
| $(C\,C^T C)$ | $D \times V$ | **Document expansion**: fills in the sparse matrix |

**Document expansion** adds words to a document because similar documents contain them. It can be seen as a form of **regularization**.

## Intuition

The scores in $R$ are a weight for each document. Multiplying by $C^T$ turns those weights back into vocabulary space: a weight for each term, which is a new query.

IR has long studied word similarity (to improve queries) and document similarity (to improve retrieval). Here they are interconnected.

## Connections

- [[Coordinate Level Matching#Matrix Representation]] introduced $Cq = r$. This is the same step done twice.
- $C^TC$ first appeared as a source of word meaning, before [[Word2Vec]]. Here the same matrix is doing [[Pseudo-Relevance Feedback]].
- For each score to be a proper dot product, the vectors must be normalized, see [[Cosine Similarity]].

## Source

- [[Dec 8#A vector-space view of RM3]]
- [[Dec 8#Vector Space]]

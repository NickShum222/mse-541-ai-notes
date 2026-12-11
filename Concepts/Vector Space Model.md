---
tags:
  - concept
aliases:
  - VSM
  - Salton's Vector Space Model
  - Term Independence Assumption
---

# Vector Space Model

## Core Idea

Salton's model represents queries and documents as vectors in a shared space where each dimension corresponds to a term. Similarity between a query and a document is then a geometric question.

## Mathematical Formulation

A document is a weighted sum of term vectors:

$$
D_{r} = \sum_{i=1}^{t}a_{ri}T_{i}
$$

- $T_{i}$: term vector defining a dimension
- $a_{ri}$: weight of term $i$ in document $r$
- $t$: number of distinct terms

Similarity is measured by the angle between query and document vectors, see [[Cosine Similarity]].

## Term Independence Assumption

In reality terms are correlated, but VSM simplifies the calculation by assuming **orthonormal term vectors**:

$$
T_{i}\cdot T_{j} = \begin{cases}
1 & i = j \\
0 & i \neq j
\end{cases}
$$

With this assumption all cross terms vanish and query-document similarity reduces to:

$$
sim(D_{r}, Q_{s}) = \sum_{i=1}^{t}a_{ri}q_{si}
$$

which is the plain dot product of [[Ranking as a Dot Product]].

## Intuition

The assumption says `petrol` and `gasoline` are as unrelated as `petrol` and `banana`: each term is its own axis at right angles to every other. That is what makes scoring a simple sum over shared terms, and it is also precisely why exact-term models suffer from [[Vocabulary Mismatch]].

[[Word Embeddings]] drop the assumption. Words get dense vectors in which related words point in similar directions, so similarity between different words is no longer zero.

## Connections

- VSM is the framework; it does not say what the weights $a_{ri}$ should be. The practical choice is given in [[TF-IDF Ranking Function]].
- It formalizes the "vector of word weights" idea from [[Automatic Indexing]], and replaces binary weights from [[Coordinate Level Matching]] with real-valued ones.
- Because documents and queries share one space, documents can be added to a query. That is how the [[Rocchio Formula]] does relevance feedback.

## Source

- [[Lecture Notes#Salton's Vector Space Model (VSM)]]
- [[Lecture Notes#Term Independence Assumption]]

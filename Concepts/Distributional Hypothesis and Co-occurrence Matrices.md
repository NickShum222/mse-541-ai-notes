---
tags:
  - concept
aliases:
  - Distributional Hypothesis
  - Co-occurrence Matrix
  - Latent Semantic Indexing
  - LSI
---

# Distributional Hypothesis and Co-occurrence Matrices

## Core Idea

**Distributional hypothesis**: a word's meaning can be inferred from the words that appear around it. The most direct way to use this is to count which words occur together, which gives a vector for each word.

> [!warning] Source note
> The lecture notes say meaning "can be internal from the words that appear around it". Read here as "inferred".

## Intuition

> "ongchoi is delicious sauteed with garlic"

You may never have seen *ongchoi*, but it appears in contexts similar to spinach and other leafy greens, so you can infer that it is a vegetable (water spinach).

## Mathematical Formulation

Represent words according to the documents in which they appear. Let

$$
C \in \mathbb{R}^{D \times V}
$$

- $D$: number of documents
- $V$: vocabulary size
- $C_{ij}=1$ if document $i$ contains word $j$, otherwise $0$

The word co-occurrence matrix is

$$
C^TC \in \mathbb{R}^{V \times V}
$$

- Each entry counts how many documents contain both words.
- Normalizing the columns of $C$ first makes their dot products equal to [[Cosine Similarity]].

This is the same binary matrix $C$ used for ranking in [[Coordinate Level Matching]]. There, $Cq$ compares *rows* (documents) with a query. Here, $C^TC$ compares *columns* (words) with each other.

## Limitations

1. **High dimensionality**: vocabulary-sized vectors can contain tens of thousands of dimensions and are sparse.
2. **Limited higher-level meaning**: co-occurrence alone may not capture broader relationships between words.

**Latent Semantic Indexing (LSI)**

- Uses singular value decomposition (SVD) to reduce dimensionality.
- Attempts to capture underlying concepts in smaller vectors.
- Was computationally expensive and had limited practical retrieval success.

We need smaller, dense vectors that preserve useful semantic relationships.

## Connections

- $C^TC$ also expands the query in the [[Matrix View of RM3]], where $C^TCQ$ is the expanded query.
- [[Word2Vec]] keeps the hypothesis and changes the method: instead of counting co-occurrences and compressing, it *learns* short vectors by predicting them.
- [[BERT Pre-Training and Fine-Tuning|Masked language modelling]] applies the same idea to whole sequences: infer a hidden token from its context, exactly as you inferred *ongchoi*.

## Source

- [[Lecture Notes#Learning Meaning From Context]]

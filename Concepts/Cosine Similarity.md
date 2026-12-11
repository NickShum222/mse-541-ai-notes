---
tags:
  - concept
aliases:
  - Cosine
---

# Cosine Similarity

## Core Idea

Measure how similar two vectors are by the angle between them, ignoring their lengths.

$$
\cos(\theta) = \frac{q \cdot d}{\lvert q \rvert \lvert d \rvert }
$$

- $q \cdot d$: dot product
- $\lvert q \rvert$: query vector length
- $\lvert d \rvert$: document vector length

## Interpretation (non-negative weights)

- **Cosine = 1**: vectors point in the same direction.
- **Cosine = 0**: vectors are orthogonal.
- Higher cosine means greater similarity.

## Intuition

A dot product grows when either vector gets longer. A long document has a long vector simply because it has more words. Dividing by the lengths removes that effect, so cosine similarity is a dot product with length normalization built in.

Equivalently: if both vectors are scaled to length 1 first, their dot product *is* their cosine.

## Where It Appears

- **[[Vector Space Model]]**: the original similarity between query and document vectors.
- **[[TF-IDF Ranking Function]]**: the $\frac{1}{|Q|}\frac{1}{|D|}$ factors are the cosine denominator. The query length can be dropped because it is the same for every document and cannot change the ranking.
- **[[Distributional Hypothesis and Co-occurrence Matrices]]**: normalizing the columns of the document-term matrix $C$ makes the entries of $C^TC$ cosine similarities between words.
- **[[Sentence-BERT]]**: at inference time two sentence embeddings are compared with $\frac{u\cdot v}{|u||v|}$.
- **[[Bi-Encoders and Dense Retrieval]]**: similarity is a dot product or cosine between query and document embeddings.

Dividing by vector length turns out to over-penalize long documents in practice, which is the starting point of [[Document Length Normalization]].

## Source

- [[Lecture Notes#Cosine Similarity]]

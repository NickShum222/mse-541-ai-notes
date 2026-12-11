---
tags:
  - concept
aliases:
  - Bi-Encoder
  - Dense Retrieval
  - ANN
  - Approximate Nearest Neighbour
---

# Bi-Encoders and Dense Retrieval

## Core Idea

A bi-encoder encodes queries and documents **separately** into dense vectors and scores them with a vector operation, typically the dot product.

```
Query ─────► Query Encoder ─────► q
                                      ┐
                                      ├──► q · d ──► Score
                                      │
Document ──► Document Encoder ──► d ┘
```

$$
Score(Q,D)=\mathbf q\cdot\mathbf d
$$

- Document embeddings can be **precomputed and stored**.
- At query time, only the query embedding must be computed.

## Intuition

This is [[Ranking as a Dot Product]] with learned features. BM25's vectors have one dimension per word; these have dimensions learned from data, so `petrol` and `gasoline` can overlap. That is how dense retrieval gets past [[Vocabulary Mismatch]].

The price of precomputing is that the document is compressed into one vector before anyone knows the question. [[Cross-Encoders]] avoid that compression but give up precomputation. The full comparison is in [[Cross-Encoders#Cross-Encoders vs Bi-Encoders]].

## Approximate Nearest Neighbour (ANN) Search

Dense vectors cannot efficiently use a traditional [[Inverted Index]], because most dimensions contain nonzero values. Every document would appear in almost every postings list.

Instead:

1. Precompute document embeddings.
2. Build specialized vector-search structures.
3. Find document vectors approximately closest to the query vector.
4. Compute exact similarity scores for selected candidates.

Steps 3 and 4 are a small [[Multi-Stage Retrieval]] of their own: cheap and approximate first, exact on the survivors.

## Two Bi-Encoders

| | [[Sentence-BERT]] | [[Dense Passage Retrieval\|DPR]] |
| --- | --- | --- |
| Purpose | General sentence similarity | Query-passage relevance |
| Encoders | One BERT, shared weights | Two independent BERTs |
| Vector from | Mean pooling (default) | `[CLS]` output |
| Trained on | Entailment / contradiction / neutral | Question-answering datasets with hard negatives |
| Compared with | Cosine | Dot product |

## In the Course

The Homework 4 extra credit uses embeddings originally containing 4,096 dimensions, truncated to 1,000.

## Connections

- What dense retrieval is good and bad at compared with [[BM25]], and how to combine them: [[Hybrid Retrieval]].

## Source

- [[Lecture Notes#Bi-Encoders and Dense Retrieval]]
- [[Lecture Notes#Dense Retrieval (Bi-Encoder)]]

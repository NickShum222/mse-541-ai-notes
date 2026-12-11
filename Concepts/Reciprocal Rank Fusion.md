---
tags:
  - concept
aliases:
  - RRF
  - Rank Fusion
---

# Reciprocal Rank Fusion

## Core Idea

Combine several ranked lists into one using document **ranks** instead of retrieval scores. Developed at the University of Waterloo.

## Mathematical Formulation

$$
RRF(d)=\sum_{r\in R}\frac{1}{k+r(d)}
$$

- $d$: document being scored
- $R$: set of rankings being combined
- $r(d)$: rank of document $d$ in ranking $r$
- $k$: smoothing parameter, conventionally **60**

(Here $R$ is a set of rankings, not the set of relevant documents as in $|R|$ elsewhere.)

## Why Ranks Instead of Scores?

Fusion faces two challenges:

- Different retrieval methods produce scores on **incompatible scales**.
- Running multiple retrieval methods increases computational cost.

A BM25 score of 14 and a dot product of 0.8 cannot be added meaningfully. "Ranked 3rd" means the same thing in both lists, so ranks solve the first problem without any normalization. The second remains.

## Key Properties

- Documents ranked highly by multiple methods receive higher scores.
- A document missing from a ranking contributes **0** from that ranking.
- Original retrieval scores are completely ignored.
- Can combine two or many retrieval methods.

## Example

Document A is at rank 1 in BM25 and rank 3 in dense retrieval.

$$
RRF(A)=\frac{1}{61}+\frac{1}{63}\approx0.0323
$$

> [!note]- Supplementary
> Comparison, not from the lecture: document B at rank 1 in BM25 and absent from the dense list gets only $\frac{1}{61} \approx 0.0164$. Even a document ranked 50th in *both* lists scores $\frac{2}{110} \approx 0.0182$ and beats it. With $k = 60$, agreement counts for more than a single top rank, because $k$ flattens the difference between neighbouring ranks.

## Connections

- The standard way to merge the two lists in [[Hybrid Retrieval]].
- $\frac{1}{k + rank}$ is a rank discount, like the $\frac{1}{\log_2(1+i)}$ in [[NDCG]]: both say higher positions are worth more. One is used to build a ranking, the other to judge one.

## Source

- [[Lecture Notes#Reciprocal Rank Fusion (RRF)]]
- [[Lecture Notes#Reciprocal Rank Fusion]]

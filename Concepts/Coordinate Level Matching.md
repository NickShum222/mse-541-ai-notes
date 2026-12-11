---
tags:
  - concept
aliases:
  - Overlap Scoring
  - Coordinate Matching
---

# Coordinate Level Matching

## Core Idea

The simplest ranking method: a document's score is the number of query terms it contains. Also called **overlap scoring**.

## Key Details

- Represent queries and documents as **binary vectors**.
- Each dimension corresponds to a token: `1` if present, `0` if absent.
- Term frequency is ignored.
- The dot product of the two vectors counts the overlapping terms.

## Matrix Representation

$$
Cq=r
$$

- $C$: document-term matrix, dimensions $D \times V$
- $q$: query vector, dimensions $V \times 1$
- $r$: result scores, dimensions $D \times 1$

Each document's score equals its number of matching query terms.

## Limitations

- Does not account for term importance or frequency.
- The maximum score equals the number of query terms, so many documents tie.
- Generally performs poorly compared with more sophisticated ranking methods.

## Why Study It

It is [[Ranking as a Dot Product]] with the crudest possible weights. Everything that follows keeps the dot product and improves the weights:

- Matching `the` should not count as much as matching `petrol`. Fixed by IDF in [[TF-IDF]].
- A document mentioning a term ten times is not the same as one mentioning it once. Fixed by TF, then refined by [[Term Frequency Saturation]].

The same binary matrix $C$ reappears later for a different purpose: $C^TC$ is the word co-occurrence matrix in [[Distributional Hypothesis and Co-occurrence Matrices]]. Multiplying $C$ by a query compares documents to a query; multiplying $C$ by itself compares words to words. Both products appear together in the [[Matrix View of RM3]], $R' = CC^TCQ$.

## Source

- [[Lecture Notes#Coordinate Level Matching]]

---
tags:
  - moc
---

# Query Feedback and Expansion Map

[[Ranking Models Map|Ranking models]] take the query as given. This map covers how to **improve the query itself**, using documents that are relevant, or assumed to be. It is another answer to [[Vocabulary Mismatch]].

## Learning Order

1. [[Relevance Feedback]]: the user says what is relevant. Powerful, but rare on the web.
2. [[Rocchio Formula]]: how to turn that feedback into a new query vector.
3. [[Pseudo-Relevance Feedback]]: skip the user and assume the top results are relevant.
4. [[RM3]]: the course's main example of it.
5. [[Matrix View of RM3]]: word similarity, document similarity, and query expansion in one equation.

## How It Fits Together

Every method builds a new query from documents. They differ in three choices:

| Method | Who says it is relevant? | Weight of each document | Original query |
| --- | --- | --- | --- |
| Rocchio (1966) | The user | Equal | Added in full |
| Cornell, TREC-2 | The user | Equal | Weight $A$ |
| RM3 (2004) | Assumed: the top $k$ | By retrieval score | Weight $1-\lambda$, about half |
| Matrix view | Assumed: every document | By retrieval score | Not kept |

> [!note]- Supplementary
> This table is a synthesis across lectures.

## Principles

- Relevant documents say where to go. Non-relevant ones only say where not to.
- **Keep the original query.** It guards against query drift.
- A little real feedback beats a lot of automatic cleverness.
- An average improvement can hide harm to many queries.

## Where Next

- [[Ranking Models Map]]: the [[Vector Space Model]] and [[BM25]], which run the expanded query.
- [[Neural Retrieval Map]]: another answer to vocabulary mismatch, and the re-rankers PRF feeds.
- [[Evaluation Map]]: checking per-topic results, not just the mean.

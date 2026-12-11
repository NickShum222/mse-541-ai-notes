---
tags:
  - concept
aliases:
  - Retrieval at Scale
  - Sharding
  - Document Sharding
  - Term Partitioning
---

# Distributed Retrieval

## Core Idea

Large search engines spread retrieval across many machines. There are two ways to cut the [[Inverted Index]]: by term or by document.

## Partitioning by Term

- Each machine stores the postings lists for certain terms.
- A query is sent only to the machines holding its query terms.

## Sharding by Document

- Each machine holds a subset of the documents (with its own index over them).
- Every machine receives the query and retrieves its local top results.
- The local results are combined into a final ranking.

Advantages of document sharding:

- Distributes computational work.
- Supports replication for fault tolerance.
- Allows retrieval over extremely large collections.

## Intuition

Document sharding works because top-$k$ retrieval merges cleanly: the global top 10 must be among the union of each shard's local top 10. Each shard runs ordinary [[Document-at-a-Time and Term-at-a-Time Scoring]] on its own slice.

> [!note]- Supplementary
> The merge argument above is not stated in the lecture notes. It is offered as the reason the "local top results, then combine" scheme gives a correct final ranking.

## Source

- [[Lecture Notes#Retrieval at Scale]]

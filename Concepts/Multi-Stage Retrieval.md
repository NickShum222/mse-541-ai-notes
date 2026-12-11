---
tags:
  - concept
aliases:
  - Retrieve and Re-rank
  - Re-ranking
  - Ranking Cascade
---

# Multi-Stage Retrieval

## Core Idea

Run a cheap ranker over the whole collection, then progressively more expensive rankers over progressively smaller candidate sets. Each stage refines the candidates before the final results are shown.

| Stage | Cost | Scope |
| --- | --- | --- |
| First | Cheap | Billions of items |
| Next | More expensive | Thousands of candidates |
| Last | Very expensive | Approximately top 10 |

## Intuition

The best rankers are too slow to run on everything, and the fast rankers are not good enough to trust for the final order. Staging balances efficiency and quality, because the expensive model only sees documents that already look promising.

It relies on the fact that a search engine can trade speed for quality ([[Search Engines vs Databases]]).

## The Standard Pipeline

```mermaid
graph TD
    Q["Query"] --> F["First stage: BM25 or dense retrieval<br/>whole collection"]
    F -->|"top 100 to 1000"| R["Re-ranker: cross-encoder"]
    R -->|"top 10 to 20"| U["User, or LLM in a RAG system"]
```

| Stage | Typical model | Why it fits there |
| --- | --- | --- |
| First | [[BM25]] over an [[Inverted Index]] | Only touches documents containing query terms; fast but limited language understanding |
| First (alternative) | [[Bi-Encoders and Dense Retrieval\|Bi-encoder]] with ANN search | Document vectors are precomputed, so query time is one encoding plus a vector search |
| Re-rank | [[Cross-Encoders\|Cross-encoder]] (monoBERT) | Reads query and passage together; accurate, but must run once per pair and nothing can be precomputed |
| Generate | LLM in [[Retrieval-Augmented Generation]] | Reads only the final handful of documents because of cost and context-window limits |

Two first-stage rankers can also run in parallel and be merged with [[Reciprocal Rank Fusion]], see [[Hybrid Retrieval]].

Two optional additions:

- **[[Pseudo-Relevance Feedback]]** between the first stage and the re-ranker, so that better candidates reach the cross-encoder.
- **LLM re-ranking**: a large language model re-orders the top of the ranking, sorting something like a bubble sort. Slow, but works very well.

## Key Consequence

A later stage can only reorder what an earlier stage passed on. A relevant document missed by the first stage is lost for good. So the first stage is judged mainly on recall and the last stage on precision at the top, which is the [[Precision and Recall]] trade-off spread across stages.

> [!note]- Supplementary
> The "lost for good" consequence is not stated in the lecture notes in these words. It follows from the staged design the notes describe.

## Source

- [[Lecture Notes#Multi-Stage Retrieval]]
- [[Lecture Notes#Traditional Retrieval vs. Retrieval-Augmented Generation (RAG)]]
- [[Lecture Notes#Cross-Encoder Re-Ranking]]
- [[Dec 8#A question: does it beat cross-encoders?]]

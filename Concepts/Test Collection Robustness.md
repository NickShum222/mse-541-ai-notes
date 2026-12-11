---
tags:
  - concept
aliases:
  - Robustness
  - Reusability
  - Incomplete Relevance Judgments
  - Missing Judgments
  - Unjudged Documents
---

# Test Collection Robustness

## Core Idea

**Robustness (reusability)** is a test collection's ability to fairly evaluate *new* retrieval systems, including ones that did not contribute to its creation. It fails when a new system retrieves relevant documents that were never judged, because unjudged documents are counted as non-relevant.

## The Mechanism

- Judging every document in a large collection is impractical.
- [[Pooling]] tries to find all or nearly all relevant documents.
- Relevant documents outside the pool remain unjudged.
- Documents missing from the qrels are **assumed non-relevant**.

Example: a new algorithm ranks an unjudged but relevant document at position 1. The evaluation treats it as non-relevant and unfairly penalizes the algorithm.

Who is affected:

- Systems that contributed to the pool are usually evaluated fairly, because their top results were judged.
- New systems may retrieve many unjudged documents.
- This can make a better retrieval system appear worse.

## Intuition

The bias runs against novelty. A system that finds the same relevant documents as the old systems is rewarded; a system that finds *different* relevant documents is punished. The more a new method differs from the methods that built the pool, the less the collection can be trusted to score it.

This matters most for neural retrieval. [[Bi-Encoders and Dense Retrieval|Dense retrievers]] are valued precisely because they find relevant documents that share no terms with the query, which are the documents a pool built from lexical systems is least likely to contain.

> [!note]- Supplementary
> The lecture notes say sparse judgments "may disadvantage newer systems that retrieve different, equally relevant documents". Naming dense retrievers as the typical case is an inference from that statement.

## What Makes a Collection More or Less Robust

- Older TREC collections used **deep pooling** (top 100 results from each run), making them relatively robust.
- Large web collections with billions of documents are more likely to have incomplete judgments.
- **Warning sign**: a large proportion of a system's retrieved documents are unjudged.

**Example: MS MARCO**

- A Microsoft test collection with roughly 500,000 training queries.
- Most topics have only about one judged relevant document.
- Sparse judgments may disadvantage newer systems that retrieve different, equally relevant documents.

## How Search Companies Handle It

Major search engines continuously collect new relevance judgments.

- They use thousands of search topics, including:
    - **Head queries**: frequently repeated queries.
    - **Tail queries**: rare or previously unseen queries.
- When a new algorithm retrieves unjudged documents near the top, human assessors judge them.
- This avoids automatically treating potentially relevant documents as non-relevant.

## Connections

- Better judging strategies that reduce the gap: [[Pooling#Better Pooling Strategies]] and [[Continuous Active Learning]].
- For generated answers there are no documents to pool at all, which makes reusability the central open problem in [[Evaluating RAG]].

## Source

- [[Lecture Notes#Challenges of Building Test Collections]]
- [[Lecture Notes#Challenges with Test Collections]]
- [[Lecture Notes#Robustness of Test Collections]]

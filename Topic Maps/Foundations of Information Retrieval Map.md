---
tags:
  - moc
---

# Foundations of Information Retrieval Map

What search is, why it is hard, and the vocabulary for talking about how well it works. Almost every later technique is an answer to a problem first stated here.

## Learning Order

**Start here**

1. [[Search Engine]]: query, match, rank, and the five components.
2. [[Search Engines vs Databases]]: results have *quality*, not correctness. This one difference creates the need for evaluation.
3. [[Information Needs and Anomalous State of Knowledge]]: the need is in the user's head; the query is a poor proxy.

**The core problem**

4. [[Library Indexes and Catalogs]]: how search worked before computers, and where the idea of a surrogate comes from.
5. [[Vocabulary Mismatch]]: **hub note**. Lists every technique in the course that attacks this problem.
6. [[Precision and Recall]]: the trade-off you face whenever you loosen or tighten matching.

**The turn to automatic, ranked search**

7. [[Cranfield Experiments]]: the evaluation method, and the finding that a document's own words represent it well.
8. [[Automatic Indexing]]: from human-assigned terms to weighted vectors, and from sets to rankings.
9. [[Multi-Stage Retrieval]]: **hub note**. How every ranker in the course fits into one pipeline.

## How It Fits Together

People describe the same thing in different words, so matching on words misses relevant items. Loosening the match finds more (recall) but lets in junk (precision). Cranfield showed that the trade-off can be *measured*, and that plain words from the text are good enough to index automatically. Weighting those words gives a ranking instead of a set, and staging cheap and expensive rankers makes good ranking affordable.

## Principles

- Optimize task success, not query speed.
- Search quality is measured, not assumed.
- Every fix for vocabulary mismatch moves you along the precision-recall trade-off.

## Where Next

- [[Text Processing Map]]: deciding which words count as the same.
- [[Evaluation Map]]: the Cranfield method grown up.
- [[Ranking Models Map]]: what the term weights should be.

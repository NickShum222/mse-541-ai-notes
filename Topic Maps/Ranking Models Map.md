---
tags:
  - moc
---

# Ranking Models Map

How to turn a query and a document into a score. This map covers the term-based tradition that ends in BM25, still the standard first-stage ranker.

## Learning Order

**The framework**

1. [[Ranking as a Dot Product]]: encode, score, rank. One formula behind nearly every ranker.
2. [[Coordinate Level Matching]]: the crudest weights, 0 or 1.

**Better weights**

3. [[TF-IDF]]: frequent here, rare elsewhere.
4. [[Vector Space Model]]: documents as vectors, terms as independent axes.
5. [[Cosine Similarity]]: compare direction, ignore length.
6. [[TF-IDF Ranking Function]]: the three ideas above in one formula.

**BM25**

7. [[Probability Ranking Principle]]: the theory it grew from.
8. [[Term Frequency Saturation]]: diminishing returns on repetition.
9. [[Document Length Normalization]]: scope vs verbosity, and the role of $b$.
10. [[BM25]]: everything combined.

**Context**

11. [[Evolution of Ranking Methods]]: the timeline from the 1960s to LLMs.

## How It Fits Together

Each model fixes a flaw in the one before:

| Model | Flaw it fixes | Flaw that remains |
| --- | --- | --- |
| Coordinate matching | Sets have no order | All terms count equally |
| TF-IDF ranking | Term importance and frequency | TF unbounded; length over-corrected |
| BM25 | Saturation; tunable length normalization | Words are still unrelated identifiers |
| Dense retrieval | Related words can match | Loses exact matches |

## Principles

- The hard part is choosing features and weights, not computing the dot product.
- Evidence has diminishing returns: the first occurrence of a term matters most.
- Longer documents are sometimes better, so normalize partially.

## Where Next

- [[Query Feedback and Expansion Map]]: improve the query itself.
- [[Indexing and Storage Map]]: computing these scores quickly.
- [[Neural Retrieval Map]]: learned features replace term counts.
- [[Evaluation Map]]: deciding which ranker is better and tuning $k_1$ and $b$.

---
tags:
  - concept
aliases:
  - DAAT
  - TAAT
  - Document-at-a-Time
  - Term-at-a-Time
  - Query Processing
---

# Document-at-a-Time and Term-at-a-Time Scoring

## Core Idea

Two orders in which to walk the [[Inverted Index#Postings List|postings lists]] of the query terms and add up scores. Both compute exactly the same scores. They differ in memory use and implementation difficulty.

Most traditional ranking functions have the form (see [[Ranking as a Dot Product]]):

$$
score(Q,D)=\sum_{i\in Q\cap D}g_i(Q)f_i(D)
$$

Instead of scoring every document, the inverted index lets the engine process **only documents containing query terms**.

## Worked Example

Query: `salt water tropical`. Postings as `(document ID : term frequency)`:

```
salt:       1:1                 4:1
water:      1:1   2:1           4:1
tropical:   1:2   2:2   3:1
```

For simplicity, score each document by summing its query-term frequencies.

| Document | Salt | Water | Tropical | Total |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 2 | 4 |
| 2 | 0 | 1 | 2 | 3 |
| 3 | 0 | 0 | 1 | 1 |
| 4 | 1 | 1 | 0 | 2 |

Final ranking: $D_1 > D_2 > D_4 > D_3$

## Document-at-a-Time (DAAT)

Finish one document's complete score before moving to the next document.

1. Retrieve postings lists for all query terms.
2. Maintain a pointer into each list.
3. Find the minimum current document ID.
4. Combine all matching term contributions for that document.
5. Insert its score into a priority queue.
6. Advance pointers and repeat.

DAAT walks the postings lists, not every document in the collection. Step 3 depends on the lists being sorted by document ID.

**Bounded priority queue.** Keeps only the highest-scoring documents. For top-10 retrieval:

- Store at most 10 documents.
- When full, replace the lowest-scoring document only if a better one appears.
- Discard lower-scoring candidates.

Advantages: low memory usage, efficient CPU cache utilization, no need to store a score for every matching document.

Disadvantage: more complicated to implement, because several postings lists are traversed simultaneously.

## Term-at-a-Time (TAAT)

Process one query term's postings list at a time.

1. Retrieve a query term's postings list.
2. Compute its score contribution for each document.
3. Add contributions to a dictionary of accumulated document scores.
4. Repeat for every query term.
5. Sort accumulated scores and return the highest-ranked documents.

```
After salt:      1:1         4:1

After water:     1:2   2:1   4:2

After tropical:  1:4   2:3   3:1   4:2
```

## Comparison

| Feature | DAAT | TAAT |
| --- | --- | --- |
| Processing order | One document at a time | One term at a time |
| Data structure | Postings pointers + priority queue | Dictionary of accumulated scores |
| Memory usage | Lower | Higher |
| Cache efficiency | Better | Generally worse |
| Implementation | More complex | Simpler |
| Course recommendation | Not preferred for assignment | **Recommended** |

## Connections

- In practice the per-term contribution is a [[BM25]] term weight rather than a raw frequency. The traversal is unchanged.
- This is the engine behind the cheap first stage of [[Multi-Stage Retrieval]].
- At very large scale the traversal is split across machines, see [[Distributed Retrieval]].

## Source

- [[Lecture Notes#Efficient Scoring with Inverted Indexes]]
- [[Lecture Notes#Document-at-a-Time (DAAT)]]
- [[Lecture Notes#Term-at-a-Time (TAAT)]]

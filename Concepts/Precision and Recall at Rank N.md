---
tags:
  - concept
aliases:
  - "P@N"
  - "R@N"
  - "P@10"
  - Precision at Rank N
  - Recall at Rank N
  - Precision at K
---

# Precision and Recall at Rank N

## Core Idea

[[Precision and Recall]] are defined for a set. A ranking is turned into a set by cutting it off at rank $N$ and treating the top $N$ as "what was retrieved".

This implements the early IR principle: *a better search engine places relevant documents near the top of the ranking.*

## Mathematical Formulation

**Precision at rank N**: fraction of the top $N$ retrieved documents that are relevant.

$$
P@N = \frac{Relevant\ documents\ in\ top\ N}{N}
$$

**Recall at rank N**: fraction of all relevant documents found within the top $N$.

$$
R@N = \frac{Relevant\ documents\ in\ top\ N}{|R|}
$$

- $|R|$: total number of relevant documents for the topic, **determined from the qrels**.
- $|R|$ is **not** the number of relevant documents found in the ranking.

## Example

Assume $|R|=4$, with relevant documents at ranks 1, 4, 5, and 8.

| Rank | Relevant? | P@Rank | R@Rank |
| --- | --- | --- | --- |
| 1 | Yes | 1.00 | 0.25 |
| 2 | No | 0.50 | 0.25 |
| 3 | No | 0.33 | 0.25 |
| 4 | Yes | 0.50 | 0.50 |
| 5 | Yes | 0.60 | 0.75 |
| 6 | No | 0.50 | 0.75 |
| 7 | No | 0.43 | 0.75 |
| 8 | Yes | 0.50 | 1.00 |

Recall never decreases as $N$ grows. Precision goes up at a relevant document and down at a non-relevant one.

## Edge Cases

- If fewer than $N$ results are returned, treat the missing ranks as non-relevant.
- If fewer than $N$ relevant documents exist, $P@N$ can never reach 1.

## Mean Precision at Rank N

- Average $P@N$ across multiple search topics.
- Common cutoffs: P@5, P@10, P@20.
- Unlike [[Average Precision]], **P@10 has a plausible user model**: a person examines the top 10 results and stops.

## Intuition

P@10 answers "how good is the first page?". It ignores order within the top 10 and everything below it. That is its strength as a user model and its weakness as an optimization signal: swapping ranks 1 and 10 changes nothing.

> [!note]- Supplementary
> The remark that P@N is insensitive to order within the top $N$ is not in the lecture notes. It follows from the formula.

## Connections

- Plotting the (recall, precision) pairs from the table gives a [[Precision-Recall Curves|precision-recall curve]].
- Averaging $P@i$ over the ranks of the relevant documents gives [[Average Precision]].
- Because $|R|$ comes from the qrels, incomplete judgments distort these numbers, see [[Test Collection Robustness]].

## Source

- [[Lecture Notes#Precision and Recall at Rank N]]
- [[Lecture Notes#Mean Precision at Rank N]]

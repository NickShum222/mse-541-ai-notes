---
tags:
  - concept
aliases:
  - Precision
  - Recall
  - Precision-Recall Trade-off
---

# Precision and Recall

## Core Idea

Two complementary measures of a retrieved **set**:

- **Precision**: of what was retrieved, how much is relevant?
- **Recall**: of what is relevant, how much was retrieved?

## Mathematical Formulation

$$
Precision = \frac{Relevant\ items\ retrieved}{Total\ items\ retrieved}
$$

$$
Recall = \frac{Relevant\ items\ retrieved}{Total\ relevant\ items\ in\ collection}
$$

Same numerator, different denominators. Precision divides by what the system returned; recall divides by what the collection contains.

## Example

A search retrieves 10 books, 2 of which are relevant. The library holds 4 relevant books.

- Precision: $2/10 = 20\%$
- Recall: $2/4 = 50\%$

## The Trade-off

- Increasing recall typically decreases precision.
- High precision minimizes irrelevant results; high recall minimizes missed relevant items.
- 100% precision and 100% recall together is the ideal and is rarely achievable.
- Extreme case: returning every document guarantees 100% recall with very poor precision.

| Technique | Effect |
| --- | --- |
| More index terms (higher exhaustivity) | Recall-enhancing |
| Indexing synonyms | Recall-enhancing |
| Using phrases | Precision-enhancing |

The same pattern recurs with every text-processing choice. [[Stemming]] and [[Stopword Removal]] change which documents match, and compound tokenization in the [[Tokenization Scheme Experiments]] deliberately emits both small parts (recall) and the combined token (precision).

## When High Recall Matters

High recall is important when missing relevant information has serious consequences:

- Research: comprehensive literature reviews
- Recruiting: finding all qualified candidates
- Patent searches: identifying existing inventions
- Legal cases: finding relevant precedents
- Medicine: finding all relevant medical information

Legal e-discovery is the setting where [[Continuous Active Learning]] is used to drive recall up at manageable human cost.

## Connections

- These definitions apply to set-based retrieval. A ranking has no single retrieved set, so the measures are recomputed at each cutoff: [[Precision and Recall at Rank N]]. See [[Automatic Indexing#Set-Based vs Ranked Retrieval]].
- Recall needs the total number of relevant items in the collection. Finding that number is the hard part of building [[Test Collections]].
- [[Multi-Stage Retrieval]] splits the trade-off across stages: early stages protect recall, late stages improve precision at the top.

## Source

- [[Lecture Notes#Precision and Recall]]
- [[Lecture Notes#When High Recall Matters]]

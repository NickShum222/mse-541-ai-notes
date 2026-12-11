---
tags:
  - concept
aliases:
  - PRP
---

# Probability Ranking Principle

## Core Idea

A search engine should rank documents by their estimated probability of being relevant to the user's information need. The most likely relevant documents go first.

## Key Details

- Originated from probabilistic approaches that distinguished relevant from non-relevant documents.
- [[BM25]] developed from this probabilistic tradition (1976–1994 in the [[Evolution of Ranking Methods]]).
- It assumes each document's usefulness can be considered **independently** of the others. This can fail when documents repeat information.

## Intuition

The [[Vector Space Model]] justifies a ranking by geometry: closer vectors are more similar. The PRP justifies it by an objective: if you must show documents in some order, showing the most probably relevant first is the best bet.

It also changes what a score means. A score is no longer a similarity but an estimate of the chance the user will judge the document relevant.

## The Independence Assumption Elsewhere

The same assumption is built into the standard evaluation measures, and causes the same blind spot:

- [[Average Precision]] and [[NDCG]] score each document against its own relevance judgment, regardless of what was ranked above it.
- So ten near-duplicate relevant documents are an optimal ranking under the PRP and under these measures, even though a user gains little after the first. See [[Cumulative Gain#No Novelty or Diversity]].

This is why side-by-side human comparisons can catch redundant results that rank-based measures miss ([[Evaluating Search Engines]]).

## Source

- [[Lecture Notes#Probability Ranking Principle (PRP)]]

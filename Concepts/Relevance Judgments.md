---
tags:
  - concept
aliases:
  - Relevance Judgements
  - Relevance
  - Graded Relevance
  - Binary Relevance
  - Preference Judgments
---

# Relevance Judgments

## Core Idea

A relevance judgment is a human assessment of whether (or how well) a document satisfies a topic. Judgments are the ground truth that offline evaluation runs on.

## Who Determines Relevance?

- **Relevance is subjective**: only the person with the [[Information Needs and Anomalous State of Knowledge|information need]] can truly determine whether a document is relevant.
- Human judgments are needed to evaluate search quality.
- Large language models may approximate human relevance judgments, but they do not directly represent human satisfaction.

## Types of Judgments

| Type | Purpose |
| --- | --- |
| Binary | Relevant or non-relevant |
| Graded | Different levels of relevance |
| Spam | Identify deceptive or malicious documents |
| Content judgments | Identify inappropriate or hateful material |
| Correctness | Determine whether information is accurate |
| Preference | Compare two documents to determine which is better |

Some tasks also evaluate properties such as source credibility.

## Graded Relevance

Binary relevance is limited because not all relevant documents are equally useful.

| Grade | Meaning |
| --- | --- |
| 0 | Non-relevant |
| 1 | Relevant |
| 2 | Highly relevant |

The scale can be extended to more levels.

The type of judgment decides which measures can be used:

- [[Average Precision]] uses **binary** judgments.
- [[NDCG]] supports **graded** judgments.

## Preference Judgments

- Humans directly compare two documents rather than assigning individual scores.
- Can reveal preferences that graded scores miss.
- Expensive, because many comparisons are required.

Comparison cost:

- Sorting documents: $O(n\log n)$
- Comparing every pair: $O(n^2)$

## Connections

- Judgments are stored as qrels in [[Test Collections]] and gathered through [[Pooling]]. What happens when they are missing is in [[Test Collection Robustness]].
- Correctness judgments exist because relevant-looking documents can be wrong ([[Relevance vs Correctness]]). Ordinary gain-based measures cannot express harm, see [[Cumulative Gain#No Negative Gain]].
- Preference judgments are how humans compare generated reports, where there is no ranked list to grade, see [[Evaluating RAG]]. Side-by-side tests ([[Evaluating Search Engines]]) are preference judgments over whole result lists.

## Source

- [[Lecture Notes#Who Determines Relevance?]]
- [[Lecture Notes#Search Engine Evaluation: Robustness, Precision, Recall and Average Precision#Types of Relevance Judgments]]
- [[Lecture Notes#Preference Judgments]]
- [[Lecture Notes#Graded Relevance]]

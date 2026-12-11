---
tags:
  - concept
aliases:
  - AP
  - MAP
  - Mean Average Precision
---

# Average Precision

## Core Idea

A single number for the quality of one ranking, using binary relevance. Take the precision at each rank where a relevant document appears, add them up, and divide by the total number of relevant documents for the topic.

## Mathematical Formulation

$$
AP = \frac{1}{|R|} \sum_{i=1}^{n}rel(i)\times P@i
$$

- $|R|$: total relevant documents from the qrels
- $n$: number of retrieved results
- $rel(i)$: 1 if the document at rank $i$ is relevant, otherwise 0
- $P@i$: precision at rank $i$ (see [[Precision and Recall at Rank N]])

## Calculating AP

Steps:

1. Identify the ranks containing relevant documents.
2. Calculate precision at each of those ranks.
3. Sum those precision values.
4. Divide by $|R|$, the total relevant documents in the qrels.

Example: $|R| = 4$, relevant documents at ranks 1, 4, 5, and 8. Precision at those ranks is 1.00, 0.50, 0.60, 0.50.

$$
AP = \frac{1 + 0.5+0.6+0.5}{4} = 0.65
$$

**Critical**: relevant documents that were not retrieved contribute zero. Always divide by $|R|$, not by the number of relevant documents retrieved.

> [!note]- Supplementary
> Illustration of the critical rule, not from the lecture: if the same ranking were cut off after rank 5, three relevant documents would be retrieved and $AP = \frac{1 + 0.5 + 0.6}{4} = 0.525$. Dividing by 3 instead would give 0.70 and reward the system for missing a document.

## Interpretation

- AP corresponds to the area under the non-interpolated [[Precision-Recall Curves|precision-recall curve]], using recall increments.
- Higher AP means relevant documents generally appear earlier in the ranking.
- AP rewards:
    - **High precision**: relevant documents near the top.
    - **High recall**: more of the relevant documents found overall.

## Mean Average Precision (MAP)

The mean of AP across multiple search topics.

$$
MAP = \frac{1}{Q}\sum_{q=1}^{Q}AP(q)
$$

- $Q$: number of search topics
- $AP(q)$: average precision for topic $q$

AP evaluates one topic; MAP averages over topics. MAP is a mean, which decides how it must be tested for significance: [[Choosing a Significance Test]].

## Advantages

- Sensitive to both precision and recall.
- Evaluates the ranking beyond just the top results.
- Provides useful feedback when optimizing retrieval algorithms.

AP is a strong general-purpose measure, especially when recall matters.

## Limitations

- Does not directly model how humans examine results.
- Rewards relevant documents deep in the ranking, even if users never view them.

Observations of real search behaviour:

- Users focus heavily on top-ranked results.
- Clicks and attention decrease rapidly at lower ranks.
- Users often stop after finding satisfactory information.

So an improvement in AP may not be an improvement people actually experience. Multiple measures are needed because different measures capture different aspects of search quality.

## Connections

- The two limitations, no user model and binary relevance only, are what [[NDCG]] was designed to address. A direct comparison is in [[NDCG#NDCG vs Average Precision]].
- MAP is the measure reported in the [[Tokenization Scheme Experiments]], and a 5% relative improvement in MAP can be meaningful ([[Practical vs Statistical Significance]]).

## Source

- [[Lecture Notes#Average Precision (AP)]]
- [[Lecture Notes#Mean Average Precision (MAP)]]
- [[Lecture Notes#Human Search Behaviour]]

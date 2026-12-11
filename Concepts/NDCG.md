---
tags:
  - concept
aliases:
  - Normalized Discounted Cumulative Gain
  - DCG
  - Discounted Cumulative Gain
  - IDCG
  - Ideal DCG
---

# NDCG

## Core Idea

**Normalized Discounted Cumulative Gain** rewards highly relevant documents appearing near the top of a ranked list.

| Component | Meaning |
| --- | --- |
| **N: Normalized** | Compare performance against the ideal ranking |
| **D: Discounted** | Lower-ranked documents contribute less value |
| **C: Cumulative** | Gains are added together |
| **G: Gain** | Value of a document to the user |

It builds two observations into [[Cumulative Gain]]:

1. Users pay more attention to higher-ranked results. → discount
2. Documents can have different degrees of relevance. → graded gain

[[Average Precision]] has neither an explicit attention model nor graded relevance.

## Discounted Cumulative Gain (DCG)

The sum of document gains, discounted according to rank:

$$
DCG@k = \sum_{i=1}^{k}\frac{g_{i}}{\log_{2}(1 + i)}
$$

- $k$: ranking cutoff
- $i$: document rank
- $g_{i}$: gain of the document at rank $i$

Logarithmic discount:

- Rank 1 receives no discount, since $\log_{2}(2) = 1$.
- Lower ranks receive progressively larger discounts.
- Reflects the decreasing likelihood that users examine lower-ranked documents.

## Determining Gain

**Method 1: direct graded relevance (course method)**

$$
g_{i} = rel_{i}
$$

Grades 0, 1, 2, 3 give gains 0, 1, 2, 3.

**Method 2: exponential gain (Microsoft variation)**

$$
g_{i} = 2^{rel_{i}} - 1
$$

| Relevance grade | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Exponential gain | 0 | 1 | 3 | 7 | 15 | 31 |

- Puts much greater emphasis on highly relevant documents.
- Gives ranking algorithms a stronger signal to prioritize the best results.

**The course always uses relevance grades directly as gains, not exponential gain.**

## Ideal DCG (IDCG)

The maximum possible DCG for a search topic.

1. Identify all documents with positive relevance judgments.
2. Sort them by gain in descending order.
3. Place the highest-gain documents at the top.
4. Calculate DCG for this ideal ranking.

Example. Suppose a collection has:

| Gain | Number of documents |
| --- | --- |
| 5 | 1 |
| 4 | 3 |
| 3 | 6 |
| 2 | 10 |
| 1 | 30 |

The ideal ranking begins:

```
Rank:  1  2  3  4  5  6  7  8  9  10 ...
Gain:  5  4  4  4  3  3  3  3  3   3 ...
```

The ideal ranking is built from **all positively judged documents in the qrels**, not from the documents the system happened to retrieve. This is the NDCG counterpart of dividing by $|R|$ in AP.

## NDCG Formula

$$
NDCG@k=\frac{DCG@k}{IDCG@k}
$$

- **NDCG = 1**: ideal ranking.
- **NDCG = 0**: no gain from retrieved documents.
- NDCG always ranges from 0 to 1.

> [!note]- Supplementary
> Worked example, not from the lecture. A topic has three relevant documents with grades 3, 2, 1. A system returns gains $3, 2, 0, 1$ at ranks 1 to 4.
>
> $DCG@4 = \frac{3}{\log_2 2} + \frac{2}{\log_2 3} + \frac{0}{\log_2 4} + \frac{1}{\log_2 5} = 3 + 1.262 + 0 + 0.431 = 4.693$
>
> Ideal order is $3, 2, 1, 0$: $IDCG@4 = 3 + 1.262 + 0.5 + 0 = 4.762$
>
> $NDCG@4 = 4.693 / 4.762 \approx 0.985$

## Why Normalize?

- Different topics have different numbers of relevant documents and different amounts of available gain.
- Raw DCG scores are therefore not directly comparable across topics.
- Dividing by IDCG measures **how close each ranking is to the best possible ranking**.

## Advantages

- Supports **graded relevance**, unlike AP.
- Rewards highly relevant documents near the top.
- Discounts lower-ranked results to better reflect user behaviour.
- Normalization makes scores comparable across topics.
- Widely used for evaluating ranking systems.

## Limitations

- **No negative gain**: cannot directly account for harmful information.
- **No novelty**: repeated or duplicate information still contributes gain.
- **No satisfaction threshold**: does not stop accumulating gain when users have found enough.
- **Unvalidated discount**: the logarithmic discount was chosen without directly fitting it to observed user behaviour.
- **Deep results still count**: the discount decreases slowly and never reaches zero.
- Does not directly account for interface design or the time required to read documents.

The first three come from the gain model itself, see [[Cumulative Gain#Limitations of the Gain Model]]. The last is what [[Time-Biased Gain]] addresses, by discounting on time instead of rank. An alternative measure, **Rank-Biased Precision (RBP)**, uses a different discount model.

## NDCG vs Average Precision

| Feature | AP | NDCG |
| --- | --- | --- |
| Relevance | Binary | Graded |
| Rewards early relevant results | Yes | Yes |
| Considers deep results | Yes | Yes, with rank discount |
| User behaviour model | No plausible direct model | Inspired by observed user behaviour |
| Normalization | Divides by total relevant documents | Divides by ideal DCG |
| Main focus | Precision and recall across the ranking | Accumulated, rank-discounted relevance |

Recommendation from the lecture:

- Use **AP and NDCG together** to see different aspects of ranking quality.
- Also examine measures such as **P@10** ([[Precision and Recall at Rank N]]).
- Consider specialized measures when existing ones do not capture the task.

## Connections

- NDCG can be seen as a very basic user simulation: users work down the list and fewer get further. [[Simulation for Evaluation]] makes that user more realistic.
- NDCG and AP both assume a ranked list with stored judgments, which is exactly what a generated report lacks ([[Evaluating RAG]]).

## Source

- [[Lecture Notes#Normalized Discounted Cumulative Gain (NDCG)]]
- [[Lecture Notes#Normalizing DCG]]
- [[Lecture Notes#Advantages and Limitations of NDCG]]
- [[Lecture Notes#NDCG vs. Average Precision (AP)]]

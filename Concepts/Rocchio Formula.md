---
tags:
  - concept
aliases:
  - Rocchio
  - Rocchio Algorithm
  - Cluster Hypothesis
  - Query Drift
  - Centroid
---

# Rocchio Formula

## Core Idea

The classic way to do [[Relevance Feedback]] in the [[Vector Space Model]]: move the query vector **toward** the average relevant document and **away from** the average non-relevant document, then search again.

## Mathematical Formulation

$$
Q_1 = Q_0 + \frac{1}{n_1}\sum_{i=1}^{n_1} R_i - \frac{1}{n_2}\sum_{i=1}^{n_2} S_i
$$

| Symbol | Meaning |
| --- | --- |
| $Q_0$, $Q_1$ | Original and new query vectors |
| $R_i$ | Documents the user marked relevant ($n_1$ of them) |
| $S_i$ | Documents the user marked non-relevant ($n_2$ of them) |

Each averaged sum is a **centroid**, the average of a set of document vectors.

**Negative components.** Subtraction can make parts of $Q_1$ negative, while retrieval vectors are usually positive. Many implementations **set negative components to zero**.

## Why Non-Relevant Documents Are Tricky

- **Relevant documents** are all examples of where to go. The **cluster hypothesis** says they are more similar to each other than to non-relevant documents, so they should sit close together.
- **Non-relevant documents** are everything else in the universe.

Suppose you are trying to find the University of Waterloo and tell someone, "I am not looking for Laurier. I am not going to Toronto." They still do not know where you want to go.

What does help: the non-relevant documents that appeared were **accidentally attracted by the query**. Work out what separates them from the relevant ones, and push away from that.

## Adding Weights (TREC-2)

Buckley, Allan, and Salton's version adds control over each part:

$$
Q_{new} = A \cdot Q_{old} + B \cdot centroid(relevant) - C \cdot centroid(non\text{-}relevant)
$$

- **$A$ significant**: the original words are usually right, so keep them.
- **$B$ larger** than $C$.
- **$C$ small**, in many formulations.

The danger being managed is **query drift**: feedback documents swamp the query and move it away from the user's original intention.

## Connections

- [[RM3]] is this weighted version applied to *assumed* relevant documents, with a weight for each document and no non-relevant part.
- $Q_1$ is simply run as a new query, scored as in [[Ranking as a Dot Product]].
- This is where the `Q0` column in TREC results files comes from: it separates the initial query's results from those of a feedback query, `Q1`.

> [!warning] Source note
> In lecture, Rocchio was described as a Cornell student of Salton's. The Dec 3 notes correct this: the 1966 thesis was presented to **Harvard**, and Rocchio's chapter is in Salton's 1971 book *The SMART Retrieval System*.

## Source

- [[Dec 3#The Rocchio formula]]
- [[Dec 3#Why non-relevant documents are tricky]]
- [[Dec 3#Weighting the parts: Buckley, Allan, and Salton at TREC-2]]

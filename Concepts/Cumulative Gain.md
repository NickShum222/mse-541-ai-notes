---
tags:
  - concept
aliases:
  - CG
  - Gain
---

# Cumulative Gain

## Core Idea

**Cumulative gain (CG)** is the total value a user accumulates while examining documents down a ranked list. Each document contributes some **gain**, representing its usefulness, and the gains add up as the user moves down the ranking.

It is the user model underneath [[NDCG]].

## Key Properties

- Gain is always non-negative: $g_{i} \geq 0$.
- Cumulative gain can only **increase or remain constant**.
- A flat section means the documents there provide no additional value.

## Comparing Search Engines

Two engines may accumulate gain differently:

- **Engine A**: accumulates gain slowly but eventually finds more useful material.
- **Engine B**: accumulates gain quickly but eventually stops finding useful material.

Which is better depends on the user's needs:

- **Quick information need**: prefer the engine that provides value earlier.
- **High-recall task**: prefer the engine that eventually retrieves more useful material.

Search quality depends both on how much gain is accumulated and on how quickly. This is the gain-curve version of crossing [[Precision-Recall Curves]].

## Intuition

Gain generalizes "relevant or not" to "how much is this worth", so it can use graded [[Relevance Judgments]]. The final total ignores *where* in the list the value sits. Discounting by rank, the "D" in NDCG, is what makes early gain count for more.

## Limitations of the Gain Model

> [!warning] Source note
> The lecture notes put these under the heading "Limitations of Cumulative Gain" but phrase each one in terms of NDCG. They are limitations of the gain model, and NDCG inherits all of them.

### No Negative Gain

- Documents are assumed to provide **positive or zero value**.
- Harmful or misleading information that negatively affects users cannot be represented.
- Users may consider incorrect information useful because they cannot tell it apart from correct information.

Health misinformation research:

- Search results can influence whether users reach correct or incorrect conclusions.
- Evaluation can consider two separate dimensions:
    - **Helpfulness**: how effectively useful information is retrieved.
    - **Harm**: how much misleading or harmful information is surfaced.

The evidence is in [[How Search Results Influence Decisions]], and the two-dimensional measure in [[Reducing Health Misinformation in Search]].

### No Novelty or Diversity

Each document is evaluated independently.

- Repeated information still contributes gain.
- Duplicate documents are not penalized.
- The model does not recognize when a user has already found enough information.

Two missing concepts:

- **Novelty**: whether a document provides new information.
- **Diversity**: whether results cover different aspects of a topic.

**Alpha-NDCG** is an extension designed to account for novelty and diversity.

The same independence assumption underlies the [[Probability Ranking Principle]], so the ranking theory and the evaluation measure share this blind spot.

### Assumes Gains Are Additive

Document values are simply added together.

- One document worth 4 = four documents worth 1.
- But users may prefer one highly relevant document over several somewhat relevant ones.

This additive model was not originally validated against actual user satisfaction, although later research found DCG correlates reasonably well with satisfaction.

## Connections

- The harm limitation becomes sharper with generated answers: an LLM can state wrong information fluently, see [[Limitations of Large Language Models#Hallucinations]].
- A measure that replaces rank with time spent is [[Time-Biased Gain]].

## Source

- [[Lecture Notes#Cumulative Gain]]
- [[Lecture Notes#Limitations of Cumulative Gain]]

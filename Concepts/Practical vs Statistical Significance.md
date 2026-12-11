---
tags:
  - concept
aliases:
  - Statistical Significance
  - Practical Significance
---

# Practical vs Statistical Significance

## Core Idea

When engine B scores higher than engine A, ask two questions, **in this order**:

1. **Practical significance**: is the improvement large enough to matter?
2. **Statistical significance**: is the improvement likely to be real rather than random noise?

An improvement must pass both.

## Intuition

The two questions are independent. The size of a difference does not tell you whether it is reliable, and its reliability does not tell you whether it is worth having.

The [[Tokenization Scheme Experiments]] show both mismatches in one table:

| Scheme | Change in MAP | Statistically significant? |
| --- | --- | --- |
| Porter stemming (LLP) | +21% | No: large but unreliable |
| Letters and digits (LLD) | +1% | Yes: reliable but small |
| Custom tokenizer (CUS) | +24% | Yes: large and reliable |

> [!note]- Supplementary
> The figures are from the lecture notes. Using them to illustrate this distinction is an addition.

## Key Details

- In IR, even a 5% **relative** improvement in MAP can be meaningful.
- Statistical testing helps determine whether an observed difference is reliable.

**Effect of scale**

- With a small number of topics, random variation can obscure real differences.
- With very large datasets, even tiny differences become statistically significant.
- Large commercial search systems may evaluate thousands or millions of interactions.
- A statistically significant improvement may be too small to justify implementation and deployment costs.

So the question that needs the most care depends on the setting. With 50 TREC topics it is usually the second; in a large-scale online test ([[Online Evaluation and A-B Testing]]) it is usually the first.

## Connections

- The second question is answered by designing [[Paired Experiments]], computing a p-value (the [[Randomization Test]] shows what that means), and [[Choosing a Significance Test|choosing a test]] that matches the reported statistic.

## Source

- [[Lecture Notes#Practical vs. Statistical Significance]]
- [[Lecture Notes#Statistical Significane]]
- [[Lecture Notes#Statistical Significance at Scale]]

---
tags:
  - concept
aliases:
  - Pairing
  - Paired Measurements
  - Test Statistic
---

# Paired Experiments

## Core Idea

Measurements vary because of external factors, which creates statistical noise. **Pairing** compares two systems under the same conditions, so that noise common to both cancels out.

In IR: evaluate systems A and B on the **same search topics** and look at the per-topic differences.

## Intuition

Topics differ enormously in difficulty. If A ran on easy topics and B on hard ones, the topic difference would swamp the system difference. Running both on the same topics removes difficulty from the comparison: a hard topic is hard for both.

Other examples:

- **Sprinters**: two runners compete in the same race, experiencing similar conditions.
- **Shoe testing**: one person wears shoes with two different rubber compounds, to control for differences in walking habits.

**General principle**

- When noise can be controlled, use **pairing**.
- When it cannot be controlled, use **randomization**.

A/B tests are the second case: the same user cannot issue the same query fresh to both engines, so users are split into groups instead ([[Online Evaluation and A-B Testing]]).

> [!note]- Supplementary
> Classifying A/B tests under the randomization half of the principle is an inference, not a statement in the lecture notes.

## Paired Measurements in IR

For each topic, calculate a score (e.g. [[Average Precision]]) for both systems:

| Topic | System A | System B | Difference (B − A) |
| --- | --- | --- | --- |
| 1 | 0.30 | 0.40 | +0.10 |
| 2 | 0.50 | 0.45 | −0.05 |
| 3 | 0.20 | 0.35 | +0.15 |

- Differences are calculated **per topic**.
- A **test statistic** summarizes the paired differences.

Common test statistics:

- Mean difference.
- Median difference.
- Number of wins versus losses.

**Important distinction**

- Mean of differences = difference of means.
- Median of differences ≠ difference of medians (in general).

The first line is why a paired test on AP differences is a test of the difference in MAP.

## Connections

- The differences feed directly into the [[Randomization Test]], which flips their signs.
- Which statistic you choose determines which test is valid, see [[Choosing a Significance Test]].

## Source

- [[Lecture Notes#Paired Experiments]]

---
tags:
  - concept
aliases:
  - Permutation Test
  - P-Value
  - Null Hypothesis
---

# Randomization Test

## Core Idea

Assume the two systems are really the same, simulate what differences chance alone would then produce, and see how often chance does as well as what you observed. That frequency is the **p-value**. Also called a **permutation test**.

## Null Hypothesis

**$H_{0}$**: systems A and B are identical in performance.

Under this assumption, score differences arise from random variation.

- If the systems are equivalent, their labels can be exchanged.
- Swapping A and B for a topic reverses the sign of its score difference.

That second point is the whole trick: "the labels do not matter" becomes "each sign is a coin flip".

## Procedure

1. Compute the observed paired differences ([[Paired Experiments]]).
2. Choose a test statistic (e.g. mean difference).
3. Randomly flip the sign of each paired difference.
4. Recalculate the test statistic.
5. Repeat many times to generate a distribution under $H_{0}$.
6. Determine how frequently simulated differences are at least as extreme as the observed difference.

## P-Value

The probability, **assuming the null hypothesis**, of observing a test statistic as extreme as or more extreme than the actual result.

For a two-tailed randomization test:

$$
p = \frac{Simulations\ with\ |T_{sim}| \geq |T_{obs}|}{Total\ simulations}
$$

**Example**

- Observed mean difference: 0.12 seconds.
- 10,000 randomization simulations.
- 114 simulations produced differences at least as extreme.

$$
p = \frac{114}{10000} = 0.0114
$$

Under $H_{0}$, a result this extreme occurs approximately 1.14% of the time.

- The smaller the p-value, the stronger the evidence **against** the $H_{0}$

## Decision Rule

- A commonly used significance level is **0.05**.
- If $p<0.05$, reject the null hypothesis.
- Otherwise, there is insufficient evidence to reject it.

Rejecting $H_{0}$ does not prove the alternative with certainty. It means the observed result would be unlikely under $H_{0}$. Nor does a small p-value say the difference is large enough to matter, see [[Practical vs Statistical Significance]].

## Connections

- It works with any test statistic, which makes it the flexible option in [[Choosing a Significance Test]].
- Understanding this test explains every other one. The paired t-test asks the same question using a formula instead of simulation, and usually gives nearly the same answer.

## Source

- [[Lecture Notes#Randomization (Permutation) Test]]

---
tags:
  - concept
aliases:
  - Paired t-Test
  - Student's Paired t-Test
  - Wilcoxon Signed-Rank Test
  - Sign Test
  - Bootstrap Test
  - Two-Tailed Test
---

# Choosing a Significance Test

## Core Idea

**Use a hypothesis test that matches the statistic you report.** If you report a difference in mean performance (such as MAP), test the mean difference, which means a two-tailed **Student's paired t-test**.

| Reported statistic | Recommended test |
| --- | --- |
| Mean / MAP | Student's paired t-test |
| Wins vs. losses | Sign test |
| Median or other custom statistic | [[Randomization Test]] |

The lecture recommends avoiding Wilcoxon for these IR comparisons.

## Five Tests Compared

A CIKM 2007 study compared the tests using IR evaluation data.

| Test | Test statistic / approach | P-value | Significant at 0.05? |
| --- | --- | --- | --- |
| **Randomization** | Randomly exchanges paired scores | 0.0138 | Yes |
| **Bootstrap** | Resampling-based testing | 0.0107 | Yes |
| **Student's paired t** | Mean paired difference | 0.0153 | Yes |
| **Wilcoxon signed-rank** | Signed ranks of differences | 0.0560 | No |
| **Sign** | Number of wins versus losses | 0.3604 | No |

- Randomization, bootstrap, and paired t-tests generally agree.
- Wilcoxon and sign tests can produce substantially different conclusions.
- The differences arise partly because the tests use **different test statistics**.

## Intuition

The tests disagree because they answer different questions about the same data. The sign test only asks how many topics B won, so a huge win and a tiny win count the same. Wilcoxon keeps the ordering of the differences but not their sizes. If B wins a few topics by a lot and loses others by a little, the mean says B is better while the win count does not. None of the tests is wrong; a mismatched one is answering a question you did not ask.

## One-Tailed vs Two-Tailed

- **One-tailed**: considers extreme results in only one direction. Under a symmetric null distribution, its p-value is half the two-tailed value.
- **Two-tailed**: considers extreme differences in **both directions**. Tests whether A and B differ, regardless of which performs better.

**Course recommendation**: always use a **two-tailed test** unless there is a strong justification for a one-tailed test.

- More conservative.
- Avoids choosing a direction simply to obtain a smaller p-value.

## Standard Procedure in IR

1. Run systems A and B on the same search topics ([[Paired Experiments]]).
2. Calculate an evaluation score (e.g. [[Average Precision]]) for each topic.
3. Compute the paired differences.
4. Calculate the mean difference (e.g. difference in MAP).
5. Perform a two-tailed paired significance test.
6. Interpret the p-value, alongside the size of the difference ([[Practical vs Statistical Significance]]).

Notes:

- Standard TREC experiments often use 50 topics. Homework 3 uses **45 topics**.
- Topic scores must be correctly aligned between systems.

**In Excel**

```
=T.TEST(A_array, B_array, 2, 1)
```

- `A_array`, `B_array`: scores for systems A and B.
- `2`: two-tailed test.
- `1`: paired t-test.

Corresponding cells in both arrays must represent the same search topic. Otherwise the pairing is meaningless.

## Source

- [[Lecture Notes#Statistical Significance Tests in IR]]
- [[Lecture Notes#One-Tailed vs. Two-Tailed Tests]]
- [[Lecture Notes#Applying Significance Testing to IR]]

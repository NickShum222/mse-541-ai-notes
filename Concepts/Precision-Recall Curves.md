---
tags:
  - concept
aliases:
  - Precision-Recall Curve
  - PR Curve
  - Interpolated Precision
---

# Precision-Recall Curves

## Core Idea

A plot of the trade-off between precision and recall as we move down a ranking.

- **X-axis**: recall (0 to 1)
- **Y-axis**: precision (0 to 1)
- Increasing recall generally reduces precision.

Each rank in a ranking contributes one (recall, precision) point, computed as in [[Precision and Recall at Rank N]].

## Interpolated Curve

- Raw precision values fluctuate as relevant and non-relevant documents appear.
- The interpolated curve uses the **highest precision achieved at each recall level or higher**.
- This produces a **monotonically decreasing** curve.

## Interpretation

- **Perfect curve**: precision stays at 1 across all recall levels.
- **Crossing curves**: one engine performs better at low recall, another at high recall.
- **One curve consistently above another**: that engine has better precision at every recall level.

## Intuition

The curve shows the whole [[Precision and Recall]] trade-off for one ranking instead of a single operating point. Crossing curves are the interesting case: there is no overall winner, and the right engine depends on whether the task is precision-oriented (a quick answer) or recall-oriented (a legal or patent search).

## Connections

[[Average Precision]] corresponds to the area under the **non-interpolated** precision-recall curve, so it compresses this picture into one number. Compressing loses information: two crossing curves can have similar AP.

## Source

- [[Lecture Notes#Precision-Recall Curves]]

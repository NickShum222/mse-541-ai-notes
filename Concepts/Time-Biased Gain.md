---
tags:
  - concept
aliases:
  - TBG
---

# Time-Biased Gain

## Core Idea

An evaluation approach that considers how much value users obtain **relative to the time they spend searching**, rather than relative to rank.

- Traditional measures like [[NDCG]] evaluate the ranking itself.
- TBG considers the **time required to find useful information**.
- It can capture improvements from user interface changes, even when the ranking stays identical.

Developed by Mark Smucker and Charles Clarke.

## Intuition

Rank is a stand-in for effort: going further down the list costs more. But the real cost is time ([[User Effort as Time]]), and time per result depends on the interface. If better snippets let a user dismiss a bad result at a glance, they reach the good documents sooner with exactly the same ranking. NDCG and [[Average Precision]] see no change. TBG does.

## Mathematical Formulation

TBG is a [[Cumulative Gain]] measure. They share a general form, and TBG changes the discount:

$$
\frac{1}{N}\sum_{k=1}^{\infty} g_k\, d_k
\qquad\longrightarrow\qquad
TBG = \sum_{k=1}^{\infty} g_k\, D(T(k))
$$

| Symbol | Meaning |
| --- | --- |
| $N$ | Normalization, so values fall between 0 and 1 across topics |
| $g_k$ | Gain at rank $k$: the probability of clicking a relevant document and recognizing it as relevant. 0 if non-relevant |
| $d_k$ | Discount: how likely the user is to reach rank $k$ |
| $T(k)$ | Expected **time** to reach rank $k$ |
| $D(t)$ | Decay: probability the user is still searching at time $t$ |

Read it as: go down the list, and discount each gain by *how long it took to get there*.

> [!warning] Source note
> The Dec 1 notes say the ranked-list version includes a normalization, but the formula they give has none.

**Decay**: exponential, with half-life $h$.

$$
D(t) = e^{-t \ln 2 / h}, \qquad h = 224 \text{ seconds}
$$

$h$ was fitted to Microsoft search logs from 2006 and 2007: the time from query to last click, dropping searches with fewer than 5 clicks (probably navigational) or over 30 minutes.

**Time to reach rank $k$**: for each earlier result, the summary is always read, and the document is read only if clicked.

$$
T(k) = \sum_{i=1}^{k-1} \Big[\, T_S + T_D(l_i)\, P(C=1 \mid R=r_i) \Big]
$$

- $T_S$: time on a summary (constant)
- $T_D(l_i)$: time on document $i$, given its length $l_i$ in words
- $P(C=1 \mid R=r_i)$: probability of clicking, given the document's true relevance

> [!warning] Source note
> The notes write $T(k)$ without brackets. Both terms are read here as inside the sum.

**Underlying integral.** Users stop at a time described by a density $f(t)$, so the expected gain is

$$
E[G(t)] = \int_0^{\infty} G(t)\, f(t)\, dt
$$

where $G(t)$ is cumulative gain at time $t$. The sum above is the practical version.

## Where the Parameters Come From

Participants saw a topic and a ranked list, and had 10 minutes to find, click through to, and save relevant documents.

| Quantity | Value |
| --- | --- |
| P(click), relevant result | 0.64 |
| P(click), non-relevant result | 0.39 |
| P(save), viewed relevant document | 0.77 |

These assume that every summary up to the last one clicked was viewed.

**Duplicates** complicated the data. On a first view, longer documents take longer to judge. On a repeat view, people remember the answer, and the time is nearly constant.

## TBG vs MAP

Across retrieval runs the two largely agree (Kendall's $\tau = 0.803$). One run looked better by time than by MAP, probably because it put shorter documents near the front, which MAP does not capture. Otherwise the two measures show little difference.

## Limitations

- **Expensive and difficult to adopt**: needs a user model that is built and calibrated.
- **Fixed decay**: as in NDCG, when users stop does not depend on what they find.
- **Simplified time**: real users speed up as they go ([[Calibrating and Validating User Models#Validation]]).

## Connections

- [[Building a User Model]] is the same idea in miniature. [[Simulation for Evaluation]] recasts it without the integral.
- [[Interface Effects on Search Performance]] shows what TBG can see that rank-based measures cannot.

## Source

- [[Lecture Notes#Time-Biased Gain (TBG)]]
- [[Dec 1#Time-biased gain]]

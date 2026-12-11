---
tags:
  - concept
aliases:
  - Precision Lists (0.3 vs 0.6)
---

# Interface Effects on Search Performance

## Core Idea

What users achieve depends on the ranking **and** the interface. A good interface helps people cope with a weak ranking, so a difference in ranking quality does not always produce an equal difference in user performance.

## One Ranking, Two Interfaces

Two systems share a ranking engine. One shows static summaries, the other [[Query-Biased Summaries|query-biased summaries]].

- NDCG, MAP, and P@10: **identical**.
- Value to users: **different**. With query-biased summaries, people save or skip results without clicking. With static ones, they click more and make more mistakes.

## Two Rankings, One Interface

Lists were built so that every 10 results held exactly 3 or exactly 6 relevant documents. Users had 10 minutes to save as many relevant documents as possible, with query-biased summaries.

| | 0.3 lists | 0.6 lists | Ratio |
| --- | --- | --- | --- |
| Precision | 0.3 | 0.6 | **2.0** |
| Relevant documents saved | 7.4 | 10.9 | **about 1.5** |

**Why not twice as many?** Skipping a non-relevant result costs much less time than viewing and saving a relevant one. (Smucker said you could answer this on an exam.)

- **0.3 lists**: mostly non-relevant, so users skip quickly and get **deeper** in 10 minutes.
- **0.6 lists**: users reach relevant documents more often, and each must be viewed and saved. They move **more slowly**.

So the 0.6 lists are twice as good by precision, and still better for users, but not twice as good *for users*.

## Connections

- Both cases are about time rather than rank, see [[User Effort as Time]].
- [[Time-Biased Gain]] captures the direction of the second effect (deeper, faster in the 0.3 lists) but gets its size wrong.
- The evidence for the first case is the [[Query-Biased Summaries#Evidence: Tombros and Sanderson (SIGIR 1998)|Tombros and Sanderson study]].

## Source

- [[Dec 1#Why time matters: query-biased summaries again]]
- [[Dec 1#Validation]]
- [[Dec 3#Validation]]

---
tags:
  - concept
aliases:
  - Interaction Cost
  - Cost in Time
  - Slow Search
---

# User Effort as Time

## Core Idea

The cost of using a search system is the **time** people spend interacting with it. So measure how long people take to get what they need, not the rank they reach.

This counts interaction time only. It ignores other costs, such as how mentally demanding a task is.

## Cost Decides Whether and Where We Search

We look up trivial things ("who was that actor?") because it is so cheap. With no cell connection, we just stop wondering.

**Slow search** is the idea that search need not always be instantaneous. It frames a puzzle: why do people use chat when it responds more slowly than a search engine?

| | Web search | Chat |
| --- | --- | --- |
| Response time | Instant | Perhaps 20 seconds |
| Work left for the user | Scroll sites, write several queries, read several pages | Read the answer |
| Good at (class answers) | Finding a particular website | Learning, explaining a concept |

Smucker's hypothesis, offered without proof: **people go to whatever lets them finish the task faster.** A slow response can still be the fast route to the final result.

## Why Time Beats Rank

- **Documents differ in length.** People should pass a short one faster than a long one, and NDCG does not model this at all.
- **Interfaces differ.** Better summaries save time with no change in ranking, see [[Interface Effects on Search Performance]].
- **There may be no ranking.** A plot of gain against time does not show whether a ranked list was involved. The same plot works for chat: how long until you reach relevant information, and how does value build up?

Time is the common unit that lets very different systems be compared.

## Connections

- [[Search Engines vs Databases]] made the same point at the start of the course: optimize *overall task time*, not query speed.
- [[Time-Biased Gain]] turns this idea into a measure.
- Because it needs no ranking, time can also be applied to conversational systems such as chat. [[Evaluating RAG]] covers the other difficulties of judging generated answers.

## Source

- [[Dec 3#Why people choose one search tool over another: cost in time]]
- [[Dec 1#From rank to time]]

---
tags:
  - concept
aliases:
  - TREC Health Misinformation Track
  - TREC Decision Track
  - Compatibility
  - Trust Model
---

# Reducing Health Misinformation in Search

## Core Idea

A system that gets better without attending to correctness also brings in more *incorrect* documents. To improve, a system must know which information is correct, and it must be evaluated on **two measures at once**: how much it helps and how much it harms.

## Measuring Help and Harm

The **TREC Health Misinformation track** (2019 to 2022, first called the Decision Track) used a measure called **compatibility**, applied twice:

- **Helpful compatibility**: how similar the ranking is to the correct, helpful information. Higher is better.
- **Harmful compatibility**: how similar it is to the incorrect, harmful information. Lower is better.

Plot each run with help on the x-axis and harm on the y-axis:

- **BM25 and similar runs lie along a diagonal.** They bring in correct and incorrect information equally. Finding more related material adds more of both.
- **The best runs are down and to the right**: more help, less harm.

**The key issue**: ordinary improvements tend to move a system *along* the diagonal. Increasing helpfulness goes along with harmfulness, and reducing misinformation also reduces helpfulness. The goal is to move down and to the right.

## Learning Which Websites to Trust

[Zhang et al. (SIGIR 2022)](https://doi.org/10.1145/3477495.3531812) move BM25 down and to the right automatically:

1. **Learn a trust model.** Take many health questions with known answers. Use a language model to detect whether each website's pages give the correct answer. Learn which sites tend to be right.
2. **Infer the truth for a new question.** Retrieve, and note which results say the treatment helps and which say it does not. Use the trust model to infer what is true: *what do the sites we trust say?*
3. **Re-rank** to bring the information believed correct to the top.

The best run overall was still a **manual** one, with a human involved.

## Intuition

People tend to take the majority of results as the truth ([[How Search Results Influence Decisions]]), so showing mostly misinformation leads to wrong decisions. The trust model brings what is believed correct to the top.

## Connections

- It answers the limitation in [[Cumulative Gain#No Negative Gain]]: rather than forcing harm into one score, measure it separately.

## Source

- [[Dec 8#Evaluating help and harm: the TREC Health Misinformation track]]
- [[Dec 8#Learning which websites to trust]]

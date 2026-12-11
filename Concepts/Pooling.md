---
tags:
  - concept
aliases:
  - TREC Pooling
  - Pool
  - Run
  - Manual Runs
---

# Pooling

## Core Idea

Nobody can judge every document for every topic. Pooling judges only the documents that *some* system ranked highly: take the top $K$ results from every submitted run, merge them into a **pool** of unique documents, and have assessors judge the pool. Everything outside the pool is assumed non-relevant.

## Intuition

The bet is that a relevant document will be ranked highly by at least one of many different systems. The more varied the systems, the better the bet. The risk is on the other side: a relevant document that no contributing system found is silently recorded as non-relevant.

## The TREC Process

1. **Hire relevance assessors and define the task.**
    - Assessors develop topics and judge relevance.
    - The search task determines what counts as relevant.
2. **Identify information needs.**
    - Assessors choose real information needs they personally care about.
3. **Create search topics.**
    - **Title**: short keyword query.
    - **Description**: one-sentence explanation of the need.
    - **Narrative**: detailed criteria for what is relevant and non-relevant.
4. **Assess topic difficulty.**
    - Assessors search the collection using an existing search engine.
    - Exclude topics that are too easy or too difficult.
    - Good topics have a mixture of easy-to-find and difficult-to-find relevant documents.
5. **Distribute topics and collect runs.**
    - Research groups receive topics and documents.
    - Each group submits a **run**: its ranked retrieval results for all topics.
6. **Pool the runs.**
    - Take the **top K documents** from every run for each topic.
    - Combine them into a set of unique documents, the **pool**.
7. **Judge pooled documents.**
    - Assessors evaluate each document in the pool.
    - The judgments become the **qrels**.
8. **Handle unjudged documents.**
    - Documents without a judgment are generally assumed **non-relevant**.
    - This assumption can introduce evaluation errors.

The assessor who invents the topic is the one who judges it, which respects the principle that only the person with the need can decide relevance ([[Relevance Judgments]]).

## Better Pooling Strategies

**Goal**: find more relevant documents while minimizing expensive human judgments.

| Method | Description |
| --- | --- |
| **Diverse runs** | Combine different retrieval techniques to find different relevant documents |
| **Manual runs** | Humans refine queries and use feedback to uncover documents automatic methods miss |
| **Move-to-front** | Judge a run until N consecutive non-relevant documents appear, then switch runs |
| **Hedge algorithm** | Estimate run quality and prioritize better-performing runs |
| **Bandit algorithms** | Balance exploring different runs with judging more deeply in promising runs |
| **Pool sampling** | Judge a sample of pooled documents and account for sampling statistically |

**Automatic vs manual runs**

- **Automatic**: an algorithm retrieves documents without human intervention on the test topics.
- **Manual**: humans interact with or refine retrieval to find additional relevant documents.

The last four methods share one idea: spend the judging budget where relevant documents are most likely to be.

## Without Pooling: Interactive Search and Judging

- Avoids pooling results from multiple research groups.
- Human assessors repeatedly search, inspect, and judge documents.
- Can produce relevance judgments comparable to traditional TREC pooling.
- Useful when building a test collection independently.

[[Continuous Active Learning]] is a machine-assisted way of doing the same thing.

## Connections

- Pooling is the practical answer to the Cranfield requirement of knowing all relevant documents ([[Cranfield Experiments]], [[Test Collections]]).
- "Diverse runs" is the same observation that motivates [[Hybrid Retrieval]]: different retrieval methods find different relevant documents.

## Source

- [[Lecture Notes#Building a TREC Test Collection]]
- [[Lecture Notes#Improving Relevance Judgment Coverage]]

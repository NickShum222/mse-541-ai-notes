---
tags:
  - concept
aliases:
  - Search Engine Components
---

# Search Engine

## Core Idea

A search engine takes a **query**, **matches** it against a collection, **ranks** what it found, and returns the results in that order. Its purpose is to help people better satisfy their [[Information Needs and Anomalous State of Knowledge|information needs]].

## Intuition

The definition has three verbs, and each one is a branch of the course:

- *Query*: the user's words are only a proxy for what they want, which is why [[Vocabulary Mismatch]] is the central obstacle.
- *Match*: finding candidates quickly is an efficiency problem solved by the [[Inverted Index]].
- *Rank*: ordering by estimated relevance is a modelling problem, see [[Ranking as a Dot Product]].

Because results are *estimates* of relevance, a search engine can be correctly implemented and still be bad. That is what separates it from a database ([[Search Engines vs Databases]]) and why [[Evaluating Search Engines|evaluation]] takes up so much of the course.

## Key Details

The goal of search engine engineering is to improve search quality and user satisfaction. Five core components:

| Component | Purpose | Where it is developed |
| --- | --- | --- |
| Collect | Gather information into the system | [[Document Store]] |
| Text Processing | Process and prepare textual information | [[Text Processing Pipeline]] |
| Ranker | Order results by estimated relevance | [[BM25]], [[Multi-Stage Retrieval]] |
| User Interface | Let people enter queries and view results | [[Query-Biased Summaries]] |
| Usage Logs | Record interactions such as queries and clicks | [[Online Evaluation and A-B Testing]] |

## Source

- [[Lecture Notes#What is a search engine]]
- [[Lecture Notes#Core Components of a Search Engine]]

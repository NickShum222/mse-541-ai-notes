---
tags:
  - concept
aliases:
  - Observe Model Predict
  - Simulated Humans
---

# Offline Evaluation

## Core Idea

Estimate search quality without testing on live users each time. Use previously collected data and relevance judgments, plus a *model* of how users behave, to **predict online performance**.

- Allows cheap, repeated experiments to compare and tune algorithms.
- Limitation: offline metrics may not accurately reflect real user satisfaction.

Contrast with [[Online Evaluation and A-B Testing]].

## Observe, Model, Predict

```mermaid
graph TD
    O["Observe real users"] --> B["Build a model"]
    B --> C["Calibrate parameters"]
    C --> V["Validate against real data"]
    V --> P["Predict search quality"]
```

**Observe.** Study how people actually interact with a search engine.

- Collect measurements of user behaviour.
- Examine queries, clicks, interactions, and outcomes.
- Identify what real-world search quality looks like.

**Model.** Build a simplified representation of real user behaviour.

1. **Create**: choose a model and define its parameters.
2. **Calibrate**: set parameter values using observed data.
3. **Validate**: check how well the model matches real observations.

A useful model must reflect real behaviour closely enough to make meaningful predictions.

**Predict.**

- Run the calibrated and validated model on different system configurations.
- Estimate which changes improve search quality.
- Repeat experiments without involving real users each time.

## Every Measure Is a User Model

This framework is the right lens for judging evaluation measures. Each measure is an implicit model of a user, and can be asked: was it calibrated and validated against real behaviour?

| Measure | Implied user | Calibrated to real behaviour? |
| --- | --- | --- |
| P@10 ([[Precision and Recall at Rank N]]) | Reads the top 10 and stops | Plausible model |
| [[Average Precision]] | No plausible direct model | No |
| [[NDCG]] | Attention decays logarithmically with rank | Inspired by behaviour, but the discount was not fitted to it |
| [[Time-Biased Gain]] | Spends time reading; explicitly modelled | Yes, which is what makes it expensive |

> [!note]- Supplementary
> This table is a synthesis. Each cell restates what the lecture notes say about that measure; the side-by-side comparison is not in the source.

## Modelling Search Behaviour

Basic interaction:

```
User → Query / Feedback → Search Engine
User ←      Results     ← Search Engine
```

Types of interaction:

- **Single query, single ranking**: the user submits one query, gets one ranked list, and explores it.
- **[[Relevance Feedback]]**: the user indicates which results are relevant, and the engine refines the query.
- **Search sessions**: multiple queries or feedback over several interactions, exploring several rankings while refining the need. More realistic but harder to evaluate.

## The Simplifying Assumption

Most offline evaluation focuses on:

**One query → one ranked list of documents**

- Ignores the complexity of multiple queries and sessions.
- Assumes users examine results starting near the top.

**Core principle: a better search engine places relevant documents near the top of the ranking.**

Everything needed to apply this principle automatically, i.e. topics, documents, and stored judgments of relevance, is packaged as a [[Test Collections|test collection]].

## Connections

- Why every measure is a user model, and why its numbers should mean something to people: [[User-Centred Evaluation]].
- The steps carried out on real data: [[Building a User Model]] (a small class example), then [[Calibrating and Validating User Models]].
- The model can also be run as a program that simulates a user: [[Simulation for Evaluation]].
- The method descends from the [[Cranfield Experiments]].
- The one-query-one-ranking simplification is what breaks for generated answers, see [[Evaluating RAG]].

## Source

- [[Lecture Notes#Online vs. Offline Evaluation]]
- [[Lecture Notes#Offline Evaluation: Observe, Model, Predict]]
- [[Lecture Notes#Modeling Search Behavior]]
- [[Dec 1#Model, calibrate, validate, predict]]

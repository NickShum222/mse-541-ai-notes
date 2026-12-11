---
tags:
  - concept
aliases:
  - Online Evaluation
  - A/B Testing
  - AB Testing
  - Online Metrics
---

# Online Evaluation and A-B Testing

## Core Idea

Measure performance using real users interacting with a live system. In an **A/B test**, different groups of people receive different versions of the engine (A vs. B), and their behaviour is compared.

## Key Details

**Online metrics** are collected from the usage logs of a live search engine (the "usage logs" component of a [[Search Engine]]):

- Click-through rates.
- Positions of clicked results.
- Return visits and query behaviour.
- Engagement: time spent using the system.
- Retention: how frequently users return.
- Purchases: whether search results lead to sales.

**A/B testing**

- Compare metrics between the groups to determine which version performs better.
- Usually conducted on a small portion of users.

**Advantage**: measures real user behaviour and outcomes.

**Limitation**: clicks and engagement do not necessarily mean users are satisfied.

## Intuition

Random assignment of users to A or B is how online evaluation handles noise it cannot control: different users, different queries, different days. Offline evaluation handles noise the other way, by running both systems on the *same* topics. The general rule is in [[Paired Experiments]]: pair when you can control the noise, randomize when you cannot.

## Online vs Offline

| Online evaluation | Offline evaluation |
| --- | --- |
| Uses real users | Uses models and existing data |
| Measures actual behaviour | Predicts user behaviour |
| Requires a live system | Supports repeated low-cost testing |
| Reflects real outcomes | May not match real outcomes |

The purpose of [[Offline Evaluation]] is to *predict* online performance. The course focuses on offline evaluation because there is no live search system to experiment on.

## Connections

- With millions of interactions, tiny differences become statistically significant, so online tests are where [[Practical vs Statistical Significance]] matters most.

## Source

- [[Lecture Notes#Evaluating Search Engine Quality]]
- [[Lecture Notes#Online Evaluation]]

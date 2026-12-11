---
tags:
  - concept
aliases:
  - User-Centered Evaluation
  - User Performance Prediction
  - System-Oriented vs User-Oriented Evaluation
---

# User-Centred Evaluation

## Core Idea

Evaluate a system by modelling the people who use it and the value they get from it. Performance is then stated **in human terms**, and an offline measure becomes a **prediction of user performance**.

## Why Not Just Use NDCG?

One day you may work on a system where you are not sure any measure you know is the right one, because goals differ:

- A company funded by ads may care about **time on site**.
- Another company may care about completed sales and high-profit items.

[[NDCG]] says nothing about either. Even a measure of value to the company is usually driven by a sense of how people use the system.

| Orientation | Measures | Example |
| --- | --- | --- |
| **System-oriented** | How the system behaves | [[Average Precision]], which in Smucker's view has no clear user model (others have tried to give it one) |
| **User-oriented** | What users experience | [[Time-Biased Gain]] |

## Numbers That Mean Something

Smucker wants measures whose numbers make sense to people, with meaning beyond "bigger is better".

| Result | What it means to a person |
| --- | --- |
| P@10 rises from 0.2 to 0.3 | One more relevant document in the top 10, on average |
| NDCG rises from 0.2 to 0.3 | Probably better, but 0.1 of gain matches nothing in our experience |
| "People will stay this many more minutes" | Completely interpretable |
| "Our engagement score rose by 0.3" | The boss asks what that means |

## Where the Data Comes From

| | Advantage | Limitation |
| --- | --- | --- |
| **In the wild**: instrument a live system | Can monitor what people do | Often hard to know what their goals are |
| **In the laboratory**: assign tasks | Can measure directly, e.g. time on task | Slow and expensive |

Studies with real people are **slow, expensive, and noisy**. They cannot support the many small comparisons needed for learning to rank, or even for tuning [[BM25#Parameter Tuning|BM25's parameters]]. A live site with millions of users could not test a whole parameter space either, and many settings would make the experience much worse for the people exposed to them. So we predict offline.

## The Optimization Cycle

```mermaid
graph LR
    U["Study users"] --> M["Build a more<br/>predictive model"]
    M --> O["Engineers optimize<br/>the system against it"]
    O --> U
```

**A better model gives better predictions, and better predictions mean that optimizing gets you what you were aiming for.** Optimizing against a loose model does not get you far. At the extreme, a perfect model would be like experimenting on real people, but fast.

## Connections

- The steps for building such a model are in [[Offline Evaluation#Observe, Model, Predict]], and [[Building a User Model]] carries them out.
- Smucker argues that the best unit is time, see [[User Effort as Time]].

## Source

- [[Dec 1#Evaluation that models the user]]
- [[Dec 1#Users in the wild and in the laboratory]]
- [[Dec 1#Every evaluation measure is a user model]]
- [[Dec 1#Model, calibrate, validate, predict]]

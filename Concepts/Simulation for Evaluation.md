---
tags:
  - concept
aliases:
  - User Simulation
  - Event Trace
  - Discrete Event Simulation
---

# Simulation for Evaluation

## Core Idea

Program a model of a user, run it over a system, and measure the resulting **event trace**: a time-stamped record of everything the user did. The analysis is the same as for a real person, but simulated users can be run over and over, with different systems behind them.

## How It Works

1. **Model the information system.** Usually an abstraction, with extraneous detail removed. For Amazon, for example, you would start by ignoring the ads.
2. **Model the user.** What can they click, view, type, and decide? When are they done? This is the hard part, so tasks and interfaces are simplified.
3. **Run it** to get an event trace.
4. **Measure the trace**: time to reach the goal, clicks, relevant documents found.

To compare engines, keep the simulated users and **swap the back end**.

## The User Model

For a results page with query-biased summaries:

```mermaid
graph TD
    S["View summary i<br/>add summary time"] -->|"click"| D["View document i<br/>add time based on its length"]
    S -->|"no click"| N["Go to summary i + 1"]
    D -->|"save"| V["Save document i<br/>if relevant, gain grows by D(t)"]
    D -->|"do not save"| N
    V --> N
```

The click and save probabilities depend on the document's known relevance: $P(C=1 \mid R=r_i)$ and $P(S=1 \mid R=r_i)$.

**This is a gross simplification.** Real people look up and down the page. Some click as they go, and others study all 10 results first. As George Box said, all models are wrong, but some are useful.

## 48 Little Users

Instead of one average user, each of the 48 study participants became their own model ([[Calibrating and Validating User Models]]). The models are probabilistic, so repeated runs give a spread of outcomes, as if 48 different people took part. It can be seen as a **discrete event simulation**: events happen, and each takes time drawn from a distribution.

## What You Gain: Distributions

[[Average Precision]] gives one number per topic. Simulation gives the **distribution of performance that users could obtain**. Comparing two TREC runs:

- **Topic 689**: clearly different distributions, so users really would experience a difference.
- **Topic 436**: different centres, but users find about as much with either run.

## Connections

- [[NDCG]] can be seen as a very basic simulation: users work down the list, and fewer get further. Each refinement adds a layer of reality. Other models let users want different amounts of information, or make them less likely to continue after finding something relevant.
- By contrast, [[Time-Biased Gain]] and NDCG both use a fixed decay that does not depend on what the user has found.
- Compare the "simulated humans" in [[Evaluating Search Engines#Families of Evaluation]], which use stored judgments and behavioural models.

## Source

- [[Dec 3#Time-biased gain as a simulation]]
- [[Dec 3#The user model]]
- [[Dec 3#What simulation gives you: distributions, not single points]]
- [[Dec 3#The takeaways]]
- [[Dec 1#The model: when do users stop?]]
- [[Dec 1#Next: evaluation as simulation]]

---
tags:
  - concept
aliases:
  - Search Engine Evaluation
  - IR as an Experimental Science
  - Evaluation Methods
---

# Evaluating Search Engines

## Core Idea

A correctly implemented search engine is not necessarily a good one, so quality has to be measured by experiment. The recurring question is: **does engine B perform better than engine A?**

## Why Evaluation Is Difficult

- Traditional software can be tested against precise specifications with unit tests.
- Search engines and AI systems can produce poor results even when implemented correctly.
- User satisfaction is subjective, which makes quality hard to measure.
- Developers must continuously measure, evaluate, and monitor performance.

Compared with machine learning:

- ML classifiers can be evaluated with labelled data and measurable error rates (e.g. 85% accuracy).
- Search is harder because relevance depends on user intent and context.
- IR simplifies subjective relevance into measurable approximations.

## IR as an Experimental Science

- Search quality must be **measured**, not assumed.
- Engineers systematically compare retrieval systems through experiments.
- Evaluation metrics should reflect actual user satisfaction.
- Poor metrics cause engineers to optimize the wrong thing.

Evaluation follows an experimental loop:

1. Form a hypothesis.
2. Measure search quality.
3. Analyze results.
4. Use the findings to develop new hypotheses.

The change under test can be a ranking algorithm, a tokenizer, a user interface, or any other component. The tradition starts with the [[Cranfield Experiments]].

## Families of Evaluation

**1. Human evaluation**

- **Field (in situ) evaluation**: observe people using search engines in their natural environments. Reveals real information needs and behaviours. Expensive and time-consuming.
- **Lab studies**: give participants controlled tasks and measure performance. Helps evaluate usability and task completion, and can reveal unexpected behaviours engineers overlook.

Improving user interaction can improve search quality without changing the ranking algorithm. The lab study of [[Query-Biased Summaries]] is the course's main example.

**2. Online metrics and A/B testing.** See [[Online Evaluation and A-B Testing]].

**3. Offline evaluation.** Compare the current engine (A) with a modified one (B) before deployment. See [[Offline Evaluation]].

- Lab studies: real people test both engines; accurate but expensive.
- **Side-by-side tests**: human assessors compare ranked result lists and judge which is better. Can identify issues such as redundant results.
- **Simulated humans**: use previously collected relevance judgments and behavioural models to evaluate results automatically. Fast, cheap, repeatable, but cannot fully capture actual human satisfaction.

> [!warning] Source note
> In the lecture notes this three-item list is numbered 1, 1, 3. The second item (online metrics and A/B testing) is taken to be item 2.

## Comparing the Methods

| Method | Main advantage | Main limitation |
| --- | --- | --- |
| Simulated humans | Fast, cheap, scalable | Approximates satisfaction |
| Side-by-side tests | Direct human comparison | Expensive and slow |
| Lab studies | Measures real task success | Small, controlled setting |
| Online metrics | Large-scale real usage | Clicks ≠ satisfaction |
| Field evaluation | Deep understanding of real behaviour | Very slow and expensive |

## Connections

- Field and lab studies also supply the data for predicting users offline, see [[User-Centred Evaluation]]. [[Simulation for Evaluation]] covers simulated users in detail.
- "Simulated humans" is what the rest of the evaluation material builds: [[Test Collections]] supply the stored judgments, and measures such as [[Average Precision]] and [[NDCG]] are the behavioural models.
- Generated answers break the stored-judgment approach, see [[Evaluating RAG]].

## Source

- [[Lecture Notes#Evaluate Search Engines and AI Systems]]
- [[Lecture Notes#Evaluating Search Engine Quality]]
- [[Lecture Notes#Comparing Evaluation Methods]]
- [[Lecture Notes#IR as an Experimental Science]]
- [[Lecture Notes#Evaluation as Experimentation]]

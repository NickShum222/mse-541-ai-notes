---
tags:
  - concept
aliases:
  - RAG Evaluation
  - TREC RAG
---

# Evaluating RAG

## Core Idea

[[Retrieval-Augmented Generation]] produces complete reports rather than document rankings, so the standard evaluation machinery does not apply. Evaluating generated answers is substantially more complex than evaluating ranked documents.

## What Breaks

| | Traditional IR evaluation | RAG evaluation |
| --- | --- | --- |
| Output judged | Ranked documents for a query | A generated report |
| Ground truth | Stored relevance judgments | No equivalent reusable judgments |
| Measure | [[Average Precision]], [[NDCG]] | Factual correctness, evidence support, coherence, usefulness |

- Different reports may contain the same facts but provide different levels of value.
- Human preferences can be subjective and expensive to collect.

## Intuition

[[Test Collections]] work because systems choose from a *fixed* set of documents: judge a document once and the label serves every future system. Each generated report is new text nobody has judged. It is the unjudged-document problem of [[Test Collection Robustness]] taken to its limit, where *every* result is unjudged.

> [!note]- Supplementary
> This framing is a synthesis. The notes state that reusable evaluation methods for RAG are the central open problem.

## Example: TREC RAG

A student deciding between living near campus and commuting:

| System | Recommendation |
| --- | --- |
| Qwen, closed-book | Make commuting work |
| Qwen, with evidence | Make commuting work |
| Smucker's experimental RAG system | Leaned toward living closer |

Even with evidence, models can arrive at different conclusions or reinforce an existing recommendation. There is no single "correct" report to compare against.

## Human vs Automated Evaluation

**Human judgments**

- Compare reports and identify preferences (preference judgments, see [[Relevance Judgments#Preference Judgments]]).
- Better reflect subjective usefulness.
- Expensive and difficult to reuse.

**Automated judgments**

- Can check whether expected information appears.
- Can assess whether statements are supported by sources.
- May reward factually complete reports that are poorly organized or unhelpful.

This is the familiar tension in [[Evaluating Search Engines#Comparing the Methods]]: closer to real satisfaction means less cheap and less repeatable.

## Research Challenges

| Factor | Challenge |
| --- | --- |
| Language model | Models change frequently and differ in capabilities |
| Retrieval quality | Irrelevant documents may mislead generation |
| Prompt design | Different instructions produce different answers |
| Evidence presentation | Document selection and formatting affect responses |
| Computational cost | More capable models and repeated experiments are expensive |
| Evaluation | Difficult to measure genuine user satisfaction automatically |

**Central problem**: developing reusable evaluation methods that predict whether a generated report genuinely satisfies the user's information need. This is the goal of [[Offline Evaluation]], predicting real satisfaction cheaply, restated for a new kind of output.

## Source

- [[Lecture Notes#TREC RAG Evaluation]]
- [[Lecture Notes#Research Challenges in RAG]]

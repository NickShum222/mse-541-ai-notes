---
tags:
  - concept
aliases:
  - CAL
  - Technology-Assisted Review
  - TAR
  - e-discovery
---

# Continuous Active Learning

## Core Idea

An iterative relevance-judging method that uses machine learning to decide which document a human should judge next. Each judgment trains the model, and the model keeps steering the human toward documents likely to be relevant.

## Process

1. A human judges a retrieved document.
2. The judgment becomes training data.
3. A model, typically logistic regression, learns from the judgments.
4. The model re-ranks the documents and selects the next promising document.
5. Repeat until sufficiently comprehensive relevance judgments are obtained.

## Key Details

- Developed by Gordon Cormack.
- Commonly used in legal **e-discovery**, also called **technology-assisted review (TAR)**.
- Can operate without traditional pooling.

## Intuition

Human judging time is the scarce resource. Most documents in a collection are non-relevant, so judging at random wastes nearly all of it. CAL spends each judgment where it is most likely to find a relevant document, and gets better at choosing as it goes.

It is [[Relevance Feedback]] in a loop: the user's judgments keep reshaping what the system retrieves, except that a trained classifier does the reshaping instead of a modified query.

## Connections

- e-discovery is a high-recall task, where missing a relevant document has serious consequences ([[Precision and Recall#When High Recall Matters]]). CAL makes high recall affordable.
- As a way to build [[Test Collections]] it is an alternative to [[Pooling]], closely related to interactive search and judging.

## Source

- [[Lecture Notes#Continuous Active Learning (CAL)]]
- [[Lecture Notes#Interactive Search and Judging]]

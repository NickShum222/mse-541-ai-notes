---
tags:
  - concept
aliases:
  - Test Collection
  - TREC
  - Text REtrieval Conference
  - Qrels
---

# Test Collections

## Core Idea

A test collection is a reusable package for evaluating retrieval systems offline, without involving real users each time. It has three components:

| Component | Description |
| --- | --- |
| **Documents** | The collection of items to search over |
| **Topics** | Descriptions of users' information needs or search tasks |
| **Relevance judgments (qrels)** | Human assessments of which documents are relevant to each topic |

**Qrels** are the files containing the human relevance judgments.

## How Evaluation Works

1. Use a topic to search the document collection.
2. Retrieve matching documents.
3. Compare the results against the relevance judgments.
4. Measure how well the engine satisfies the information need.

Because the judgments are stored, step 3 is automatic. Any number of engines can be compared cheaply and repeatably. This is what makes [[Offline Evaluation]] practical.

## The Goal and the Difficulty

**Goal**: identify **all or nearly all relevant documents** for each topic.

Why not just judge each engine's top 10?

- If engines A and B retrieve different documents, those results can be judged.
- A future engine C may retrieve entirely new documents with unknown relevance.
- Without comprehensive judgments, the collection cannot reliably be reused.

Challenges:

- Large collections make it impractical for humans to examine every document.
- Missing judgments cause relevant documents to be treated as non-relevant.
- That introduces errors into the measurements.

Reusable offline evaluation requires near-complete judgments, and those are expensive and difficult to obtain. The standard compromise is [[Pooling]]; what goes wrong when the compromise fails is covered in [[Test Collection Robustness]].

Completeness matters numerically too: recall, [[Average Precision]], and the ideal ranking in [[NDCG]] all depend on $|R|$, the total number of relevant documents in the qrels.

## History

- **[[Cranfield Experiments]]**: established early test collections with manually judged documents.
- **Ideal test collection**: proposed by Karen Spärck Jones and Keith van Rijsbergen, but too expensive to build.
- **TREC**: created large-scale test collections using digitally available documents.

## TREC

- **TREC (Text REtrieval Conference)**: an annual conference focused on evaluating information retrieval systems.
- Organized by **NIST** (National Institute of Standards and Technology), which develops standards and methods for measuring search engine quality.
- Each year TREC organizes different **tracks**, each focused on a specific IR task. A track typically involves:
    1. Collecting documents.
    2. Defining search tasks.
    3. Establishing methods to evaluate search quality.

The step-by-step process is in [[Pooling#The TREC Process]]. A recent track evaluates generated answers rather than rankings, see [[Evaluating RAG]].

## Connections

- What a judgment can record (binary, graded, preference) is in [[Relevance Judgments]].
- Test collections also serve as training data. MS MARCO, with hundreds of thousands of judged query-passage pairs, is used to fine-tune [[Cross-Encoders]].

## Source

- [[Lecture Notes#TREC and Test Collections]]
- [[Lecture Notes#Relevance Judgements]]
- [[Lecture Notes#Test Collections and Relevance Judgements]]

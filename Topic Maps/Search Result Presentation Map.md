---
tags:
  - moc
---

# Search Result Presentation Map

What the user sees once the ranking is done. A small topic with an important lesson: you can improve search without touching the ranker.

## Learning Order

1. [[Query-Biased Summaries]]: what they are, and the evidence that they work.
2. [[Sentence Segmentation]]: splitting a document into candidate sentences.
3. [[Extractive Summarization and Sentence Scoring]]: choosing the best ones.

## How It Fits Together

```mermaid
graph LR
    D["Document + query"] --> S["Split into sentences"]
    S --> K["Tokenize and score"]
    K --> T["Select top sentences"]
    T --> H["Display with query terms highlighted"]
```

The document text comes from the [[Document Store]]. The result plays the role of the *surrogate* in [[Library Indexes and Catalogs]]. Selecting sentences is a miniature search engine in which sentences are the documents.

## Principles

- Interface improvements are search improvements.
- Keep the original sentence for display and the tokenized one for scoring.
- Rank-based measures miss these gains; [[Time-Biased Gain]] was designed to see them.
- A good interface limits the damage of a weak ranking, see [[Interface Effects on Search Performance]].

## Where Next

- [[Evaluation Map]]: measuring the ranking itself.
- [[User-Centred Evaluation Map]]: measuring what users experience.
- [[Large Language Models and RAG Map]]: the other way to present results, generating an answer.
- [[Ranking Models Map]]: the full-size version of sentence scoring.

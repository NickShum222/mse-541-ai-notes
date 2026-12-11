---
tags:
  - concept
aliases:
  - Text Processing
---

# Text Processing Pipeline

## Core Idea

Convert raw document text into **tokens** that can be indexed. A token is a substring of text, typically a word or term. The pipeline decides what counts as "the same word", and therefore what can match.

```mermaid
graph TD
    D["Document text"] --> T["Tokenization<br/>lowercase and split"]
    T --> S["Stopword removal (optional)"]
    S --> M["Stemming"]
    M --> I["Final tokens for indexing"]
```

| Stage | Purpose | Note |
| --- | --- | --- |
| [[Tokenization]] | Lowercase text and split it into tokens | Always applied |
| [[Stopword Removal]] | Optionally remove common words (`the`, `of`, `a`) | Less common today |
| [[Stemming]] | Convert related words to a common stem | Recall-enhancing |

## The Consistency Rule

**Queries and documents must undergo identical text processing.**

- The engine matches query tokens against indexed document tokens.
- Different processing rules prevent valid matches.

Example: document token `usa`, query token `USA`. Without consistent lowercasing they do not match.

The rule applies wherever tokens are compared. When building [[Extractive Summarization and Sentence Scoring|query-biased summaries]], sentences and the query must be tokenized the same way too.

## Intuition

Every stage merges things that were distinct: `USA` with `usa`, `running` with `run`. Merging more increases matches (recall) and risks false matches (precision). The pipeline is a set of dials on the [[Precision and Recall]] trade-off, and a first line of defence against [[Vocabulary Mismatch]].

How much each dial matters was measured in the [[Tokenization Scheme Experiments]].

## Connections

- The output tokens are what the [[Inverted Index]] stores and what [[TF-IDF]] and [[BM25]] count.
- Neural models use a different front end: [[Byte Pair Encoding]] produces subword tokens and skips stopword removal and stemming entirely.

## Source

- [[Lecture Notes#Text Processing Pipeline]]
- [[Lecture Notes#Consistency Between Queries and Documents]]

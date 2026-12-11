---
tags:
  - concept
aliases:
  - Stemmer
  - Conflation
  - Porter Stemmer
  - Krovetz Stemmer
---

# Stemming

## Core Idea

Combine related word forms into a common **stem** so that they match each other:

`run, runs, running, runner` → `run`

The primary goal is to increase recall. Combining different word forms into one representation is called **conflation**.

## Intuition

A query for `running` should usually find a document that says `runs`. Exact matching misses it. Stemming is the cheapest fix for this kind of [[Vocabulary Mismatch]], and it was one of the two improvements (with synonyms) identified in Cranfield 2 of the [[Cranfield Experiments]].

## Key Details

- **Stem**: the common form produced by stemming; may not be a real word.
- **Lemma**: a valid dictionary word.

| Porter Stemmer | Krovetz Stemmer |
| --- | --- |
| Rule-based | Rule-based with dictionary validation |
| May produce non-words | Attempts to produce valid dictionary words |
| Commonly used | Less commonly used |
| Example: `abusing → abus` | Rejects transformations that produce non-words |

- Porter: simpler and widely used.
- Krovetz: requires a dictionary and more complex processing.

## The Precision Cost

Stemming can incorrectly combine unrelated words.

`organizer → organ`

- Benefit: matches related forms such as `organizer` and `organizing`, increasing recall.
- Drawback: may retrieve documents about body organs or musical instruments, reducing precision.

Stemming generally enhances recall but can hurt precision through incorrect conflation. It is a textbook instance of the [[Precision and Recall]] trade-off.

## Evidence

In the [[Tokenization Scheme Experiments]], Porter stemming on the baseline (LLP) improved MAP by 21%, yet the difference was **not statistically significant**. The instructor suggests the effect varies a lot across queries: stemming helps some topics greatly and hurts others. That is exactly the situation [[Paired Experiments]] and significance testing are designed to expose, see [[Practical vs Statistical Significance]].

## Connections

- [[Byte Pair Encoding]] does not stem. It learns stems and endings as separate subword tokens.
- [[Bi-Encoders and Dense Retrieval|Dense retrieval]] addresses the same mismatch at the level of meaning rather than spelling, so it also covers cases stemming cannot (`petrol` and `gasoline`).

## Source

- [[Lecture Notes#Stemming]]
- [[Lecture Notes#Cranfield 2: Document Representation]]

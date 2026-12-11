---
tags:
  - concept
aliases:
  - Extractive Summarization
  - Sentence Scoring
  - Turpin et al. 2007
---

# Extractive Summarization and Sentence Scoring

## Core Idea

**Extractive summarization** selects existing sentences from a document rather than generating new text. To build a [[Query-Biased Summaries|query-biased summary]], score every sentence against the query and keep the best ones.

It is a small retrieval problem in which **sentences act as documents**.

## Process

1. Split the document into sentences ([[Sentence Segmentation]]).
2. Tokenize the sentences and the query consistently.
3. Score each sentence based on its relevance to the query.
4. Select the highest-scoring sentences.
5. Display their original text as the summary.

Step 2 is the [[Text Processing Pipeline#The Consistency Rule]] again.

## Scoring Features (Turpin et al., 2007)

| Feature | Definition | Purpose |
| --- | --- | --- |
| $h$ | 1 if the sentence is a heading, otherwise 0 | Reward headings |
| $l$ | 2 if first sentence, 1 if second, otherwise 0 | Reward early sentences |
| $c$ | Total occurrences of query terms, including repetitions | Reward query-term frequency |
| $d$ | Number of distinct query terms matched | Reward query coverage |
| $k$ | Length of longest contiguous run of query terms | Reward phrase-like matches |

- **$h$**: headings often summarize important content. Requires recognizing headings during document processing.
- **$l$**: early sentences, especially in news articles, often contain the most important information.
- **$c$**: `cat` appearing twice contributes 2.
- **$d$**: for a three-term query, the maximum value is 3.
- **$k$**: rewards adjacent query terms, capturing phrases and concentrated matches.

> [!note]- Supplementary
> Worked example, not from the lecture. Query: `tropical fish tank`. Sentence (third in the document, not a heading): "A fish tank for tropical fish needs a heater."
>
> - $h = 0$, $l = 0$
> - $c = 4$ (`fish`, `tank`, `tropical`, `fish`)
> - $d = 3$
> - $k = 2$ (`fish tank`, or `tropical fish`)
>
> With equal weights of 1, $v = 0 + 0 + 4 + 3 + 2 = 9$.

## Combining Features

$$
v=w_{h}h+w_{l}l+w_{c}c+w_{d}d+w_{k}k
$$

- The weights are one possible linear combination. The lecture does **not prescribe specific values**.
- A simple implementation can use equal weights.
- Insert each sentence into a max heap with score $v$.
- Extract the highest-scoring sentences to construct the summary.

The algorithm is flexible. Features such as heading detection can be omitted if they are not implemented.

## Connections

- The features echo document ranking: $c$ is term frequency ([[TF-IDF]]) and $d$ is [[Coordinate Level Matching]]. There is no IDF, so every query term counts equally. $k$ adds word order, which bag-of-words rankers such as [[BM25]] ignore.
- The contrast is *generating* new text with an LLM. [[Retrieval-Augmented Generation]] combines both: it selects relevant excerpts, then generates from them. An extracted sentence is always the document's own wording; a generated one may say something the source does not.

## Source

- [[Lecture Notes#Extractive Summarization]]
- [[Lecture Notes#Sentence Scoring: Turpin et al. (2007)]]

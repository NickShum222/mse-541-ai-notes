---
tags:
  - concept
aliases:
  - PRF
  - Pseudo Relevance Feedback
  - Blind Feedback
  - Local Feedback
  - Query Expansion
---

# Pseudo-Relevance Feedback

## Core Idea

Assume the top $k$ results of a first retrieval are relevant, do [[Relevance Feedback]] on that assumption, and show the user only the second ranking. It needs no human, so it is also called **blind feedback**.

It is a form of **query expansion**: automatically adding words to the query to fix [[Vocabulary Mismatch]].

## How It Works

```mermaid
graph LR
    Q["Query"] --> I["Initial retrieval<br/>(hidden from user)"]
    I -->|"top k, assumed relevant"| F["Build new query"]
    F --> R["Second retrieval"]
    R --> U["User sees this ranking"]
```

**The first retrieval is never shown to the user.** This is a common point of confusion.

To build the new query you could simply apply the [[Rocchio Formula]]. [[RM3]] is a later, probabilistic method, and the course's main example.

## When It Works and When It Fails

| Top $k$ documents | Effect |
| --- | --- |
| Mostly relevant | Adds good words and weights them well. A huge win, especially for queries of only a couple of words |
| Some are *random* non-relevant documents | Little harm: they cover different things, so they add no coherent set of terms |
| Most are non-relevant and share **one topic** | The query drifts toward that topic |

**It helps on average, and the average hides the harm.** Reports say MAP went up, but often leave out *how many* queries were hurt and by how much. Are a few big wins worth many losses?

## Cost: Re-Rank or Retrieve Again?

A re-ranker only reorders the top 50 or 100. PRF usually runs an **entirely new retrieval**, and expanded queries are expensive: each extra word means another postings list to read from the [[Inverted Index]]. Going from 3 words to 500 may no longer be instantaneous.

A cheaper option is to score only the **top 1,000** documents with the expanded query. This often works about as well, because the first retrieval usually found the good material and it only needs reordering.

## Where It Sits in a Pipeline

PRF does **not** beat [[Cross-Encoders]]. It feeds them:

$$
\text{BM25} \rightarrow \text{PRF expansion} \rightarrow \text{cross-encoder re-ranking}
$$

This is most useful when the cross-encoder re-ranks fairly deep (100 or more).

If expansion might ruin the ranking, make the **first retrieval higher precision at the cost of recall**, e.g. by favouring documents that contain the query's phrases. Then the very top documents can be trusted.

## Connections

- The harm stays hidden because MAP is a mean over topics, see [[Average Precision#Mean Average Precision (MAP)]].
- [[Bi-Encoders and Dense Retrieval]] are another way to handle vocabulary mismatch: they match `petrol` to `gasoline` without needing exact terms.

**History.** The idea dates to the late 1970s: Attar and Fraenkel's "local feedback" (1977), and Croft and Harper (1979).

## Source

- [[Dec 3#Pseudo-relevance feedback]]
- [[Dec 8#When it fails]]
- [[Dec 8#A question: does it beat cross-encoders?]]

---
tags:
  - concept
aliases:
  - Dense Retrieval vs BM25
  - Sparse vs Dense Retrieval
---

# Hybrid Retrieval

## Core Idea

Combine sparse (lexical) and dense (semantic) retrieval to benefit from both: [[BM25]]'s exact matching and dense retrieval's ability to overcome [[Vocabulary Mismatch]].

```mermaid
graph TD
    Q["Query"] --> B["BM25"]
    Q --> D["Dense retrieval"]
    B --> A1["Ranked list A"]
    D --> A2["Ranked list B"]
    A1 --> R["Reciprocal Rank Fusion"]
    A2 --> R
    R --> C["Combined ranking"]
```

## Why Neither Is Enough

| | [[BM25]] (sparse) | [[Bi-Encoders and Dense Retrieval\|Dense retrieval]] |
| --- | --- | --- |
| Matches on | Exact tokens | Contextual meaning |
| `petrol` finds `gasoline` | No | Yes |
| Specific patent number | Yes, exact token match | Harder; exact-match information can be lost |
| Document processing cost | Tokenize and index | Computing embeddings is expensive |
| Changing the model | Re-weighting | Requires re-encoding documents |
| Search structure | [[Inverted Index]] | ANN search |

**Advantages of dense retrieval**

- Captures contextual relationships between words.
- Handles vocabulary mismatch.
- Can retrieve semantically related terms without exact token matches.

**Limitations of dense retrieval**

- Computing document embeddings is expensive.
- Changing the embedding model requires re-encoding documents.
- Dense representations can lose exact-match information.

> [!note]- Supplementary
> The BM25 cells for processing cost and model changes are inferred by contrast; the notes list only the dense side.

## Intuition

The two methods fail on different queries. Where one misses a relevant document the other often finds it, and a document both rank highly is a safer bet than one that only a single method likes.

## Connections

- The lists cannot be merged by score, because BM25 scores and dot products are on incompatible scales. [[Reciprocal Rank Fusion]] solves this by using ranks.
- The fused list usually serves as the first stage of [[Multi-Stage Retrieval]], where the extra recall matters most.
- "Different methods find different relevant documents" is also the reason TREC pools diverse runs, see [[Pooling]].

## Source

- [[Lecture Notes#Dense Retrieval vs. BM25]]
- [[Lecture Notes#Why Combine Rankings?]]

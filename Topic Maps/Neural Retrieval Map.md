---
tags:
  - moc
---

# Neural Retrieval Map

BM25 sees words as unrelated identifiers. This map covers how machines learn that `big` and `large` are related, and how that knowledge is used to retrieve and re-rank.

## Learning Order

**Meaning as vectors**

1. [[Word Embeddings]]: why, and how they sit inside neural models.
2. [[Distributional Hypothesis and Co-occurrence Matrices]]: meaning from context, by counting.
3. [[Word2Vec]]: meaning from context, by predicting.

**Contextual models**

4. [[BERT]]: one vector per token, depending on the whole sequence.
5. [[BERT Pre-Training and Fine-Tuning]]: MLM, NSP, then a task.

**Retrieval with BERT**

6. [[Cross-Encoders]]: read query and passage together. Accurate, slow.
7. [[Bi-Encoders and Dense Retrieval]]: encode separately. Precomputable, searchable with ANN.
8. [[Sentence-BERT]]: a bi-encoder for sentence similarity.
9. [[Dense Passage Retrieval]]: a bi-encoder for relevance, trained on hard negatives.

**Combining**

10. [[Hybrid Retrieval]]: BM25 and dense retrieval fail differently, so use both.
11. [[Reciprocal Rank Fusion]]: merge by rank, not score.

## How It Fits Together

The first half is one idea refined three times: count contexts, predict contexts, then predict tokens from the full sequence. Each yields better vectors, and none needs human labels.

The second half is one decision: **when do query and document meet?**

| They meet... | Model | Consequence |
| --- | --- | --- |
| Inside the network | Cross-encoder | Best accuracy, no precomputation → re-rank |
| Only at the final dot product | Bi-encoder | Precomputed documents → first stage |

## Principles

- Raw text supplies its own training labels.
- Train on a pretext task, keep the representation.
- The negatives you train on determine the distinctions you learn.
- Semantic matching complements exact matching; it does not replace it.

## Where Next

- [[Ranking Models Map]]: the lexical methods these build on and work alongside.
- [[Text Processing Map]]: [[Byte Pair Encoding]], the input to these models.
- [[Large Language Models and RAG Map]]: decoders, and what retrieval does for them.
- [[Multi-Stage Retrieval]]: where each model sits in a real system.

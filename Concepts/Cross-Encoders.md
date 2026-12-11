---
tags:
  - concept
aliases:
  - Cross-Encoder
  - monoBERT
  - MaxP
---

# Cross-Encoders

## Core Idea

A cross-encoder reads the query and the passage **together** and directly outputs a relevance score. **monoBERT** is a [[BERT]] model fine-tuned to do this.

```
[CLS] Query [SEP] Passage [SEP]
                 ↓
                BERT
                 ↓
           CLS Embedding
                 ↓
         Relevance Score
```

- Query and passage are processed together.
- BERT considers their contextual relationships.
- A classifier produces a relevance score.

## Intuition

Because both texts are in the same input, every query word can be interpreted in light of every passage word, and vice versa. That is the source of the accuracy. It is also the source of the cost: the result depends on the pair, so nothing about a document can be computed before the query arrives.

## Training monoBERT

- Fine-tuned on **MS MARCO**, containing hundreds of thousands of query-passage relevance examples.
- Learns general query-passage relevance rather than memorizing specific queries.
- Uses labelled relevant and non-relevant pairs.

| Model | Parameters |
| --- | --- |
| BERT-base | 110 million |
| BERT-large (monoBERT) | 340 million |

## Handling Long Documents

BERT's 512-token limit prevents processing many complete documents.

**First passage (FirstP)**

- Use only the beginning of the document.
- Risk missing relevant information later in the text.

**Chunking (MaxP)**

- Divide the document into overlapping passages.
- Score each passage separately.
- Use the highest passage score as the document's score.

$$
Score(Q,D)=\max_{p\in D}Score(Q,p)
$$

Another approach is **SumP**, which sums passage scores.

MaxP says a document is as relevant as its best passage. SumP gives longer documents more chances to accumulate score, so it reopens the question of [[Document Length Normalization]].

> [!note]- Supplementary
> The comment on SumP and document length is an inference, not from the lecture notes.

## Re-Ranking

Cross-encoders are too expensive to evaluate on every document in a large collection. Instead, they re-rank a short candidate list:

```
Query → BM25 Retrieval → Top 100 Documents → monoBERT → Re-Ranked Results
```

**Advantages**

- Understands query-document relationships more effectively than [[BM25]].
- Improves the ranking of relevant documents near the top.

**Disadvantages**

- Computationally expensive.
- Must jointly process every query-passage pair.
- Document scores cannot be precomputed independently of the query.

This makes it the second stage of [[Multi-Stage Retrieval]].

## Cross-Encoders vs Bi-Encoders

| Feature | Cross-encoder | [[Bi-Encoders and Dense Retrieval\|Bi-encoder]] |
| --- | --- | --- |
| Inputs | Query and document together | Query and document separately |
| Output | Direct relevance score | Separate embeddings |
| Similarity | Learned classifier | Dot product or cosine |
| Precompute documents | No | Yes |
| Computational cost | High per pair | Lower at retrieval time |
| Typical application | Re-ranking | First-stage dense retrieval |
| Example | monoBERT | DPR |

**Core trade-off**: cross-encoders perform richer joint comparisons, while bi-encoders provide faster retrieval through precomputed embeddings.

## Source

- [[Lecture Notes#monoBERT: Cross-Encoder Retrieval]]
- [[Lecture Notes#Cross-Encoders vs. Bi-Encoders]]

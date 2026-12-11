---
tags:
  - concept
aliases:
  - History of Ranking
---

# Evolution of Ranking Methods

## Core Idea

A timeline of how ranking moved from exact matching to learned language understanding. Modern systems often combine traditional retrieval with neural models.

| Period | Approach | Key idea | Notes |
| --- | --- | --- | --- |
| 1960s–1970s | Vector Space Model | Move from Boolean retrieval to ranked documents | [[Vector Space Model]], [[TF-IDF Ranking Function]] |
| 1976–1994 | Probabilistic Models / BM25 | Model term occurrence in relevant vs. non-relevant documents | [[Probability Ranking Principle]], [[BM25]] |
| ~1998 | Language Modeling | Model language to improve retrieval | Relevance models and [[RM3]] (2001–2004) grew from it |
| 2000s–2010s | Learning to Rank | Learn ranking functions using machine learning | |
| 2013–2018 | Deep Learning | Neural network retrieval approaches | [[Word2Vec]] (2013) |
| 2019 | BERT / Transformers | Major improvements in language-based retrieval | [[BERT]], [[Cross-Encoders]], [[Bi-Encoders and Dense Retrieval]] |
| 2022 onward | Large Language Models | Enable chat-based retrieval and generation | [[Decoder Language Models]], [[Retrieval-Augmented Generation]] |

## Key Points

- **BM25** became a highly effective traditional ranking method. It is still the usual first stage of [[Multi-Stage Retrieval]].
- **BERT** introduced major improvements through transformer-based representations.
- Modern systems often combine traditional retrieval with neural models, see [[Hybrid Retrieval]].

## Source

- [[Lecture Notes#Evolution of Ranking Methods]]

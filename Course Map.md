---
tags:
  - moc
aliases:
  - MSE-541 Course Map
---

# Course Map

Entry point for the MSE-541 (search engines) knowledge base, built from [[Lecture Notes]], [[Dec 1]], [[Dec 3]], and [[Dec 8]]. Organized using the Zettelkasten method with Obsidian.

## The Course in One Paragraph

People have information needs they describe imperfectly. A search engine processes text into tokens, indexes them, scores documents against the query, and presents the best ones. Because results are estimates of relevance rather than correct answers, quality has to be measured by experiment. Term-based ranking peaks with BM25; feedback improves the query itself; neural models add an understanding of meaning; and RAG hands the retrieved evidence to a language model that writes the answer. In the end, what counts is what people get out of it: how fast they finish, and whether they decide well.

## How the Topics Depend on Each Other

```mermaid
graph TD
    F["Foundations"] --> T["Text Processing"]
    F --> E["Evaluation"]
    T --> I["Indexing and Storage"]
    I --> R["Ranking Models"]
    R --> Q["Query Feedback and Expansion"]
    R --> N["Neural Retrieval"]
    R --> P["Result Presentation"]
    E --> P
    E --> U["User-Centred Evaluation"]
    P --> U
    N --> L["LLMs and RAG"]
    P --> L
    E --> L
```

## Recommended Order

| | Topic map | Question it answers |
| --- | --- | --- |
| 1 | [[Foundations of Information Retrieval Map]] | What is search, and why is it hard? |
| 2 | [[Text Processing Map]] | Which strings count as the same word? |
| 3 | [[Indexing and Storage Map]] | How do we find candidates fast? |
| 4 | [[Ranking Models Map]] | How do we score a document? |
| 5 | [[Evaluation Map]] | How do we know it is any good? |
| 6 | [[Search Result Presentation Map]] | What should the user see? |
| 7 | [[User-Centred Evaluation Map]] | What do people actually get out of it? |
| 8 | [[Query Feedback and Expansion Map]] | How do we improve the query itself? |
| 9 | [[Neural Retrieval Map]] | How do we match meaning, not just words? |
| 10 | [[Large Language Models and RAG Map]] | How do we generate answers from evidence? |

Evaluation depends only on Foundations, so it can be studied any time after step 1.

## Threads That Run Through Everything

If you only follow a few paths, follow these. Each connects ideas from several different lectures.

1. **Different words, same meaning.** [[Library Indexes and Catalogs]] → [[Vocabulary Mismatch]] → [[Stemming]] → [[Relevance Feedback]] → [[RM3]] → [[Word Embeddings]] → [[Bi-Encoders and Dense Retrieval]] → [[Hybrid Retrieval]]
2. **Ranking is a dot product; the weights keep improving.** [[Coordinate Level Matching]] → [[TF-IDF Ranking Function]] → [[BM25]] → [[Dense Passage Retrieval]]. See [[Ranking as a Dot Product]].
3. **Cheap first, expensive last.** [[Inverted Index]] → [[BM25]] → [[Cross-Encoders]] → [[Retrieval-Augmented Generation]]. See [[Multi-Stage Retrieval]].
4. **Every measure is a model of a user.** [[Precision and Recall at Rank N]] → [[Average Precision]] → [[NDCG]] → [[Time-Biased Gain]] → [[Simulation for Evaluation]]. See [[Offline Evaluation]] and [[User-Centred Evaluation]].
5. **Judgments are the bottleneck.** [[Cranfield Experiments]] → [[Test Collections]] → [[Pooling]] → [[Test Collection Robustness]] → [[Evaluating RAG]]
6. **Text trains its own models.** [[Distributional Hypothesis and Co-occurrence Matrices]] → [[Word2Vec]] → [[BERT Pre-Training and Fine-Tuning]] → [[Decoder Language Models]]
7. **Relevant is not the same as correct.** [[Relevance Judgments]] → [[Cumulative Gain]] (no negative gain) → [[Relevance vs Correctness]] → [[How Search Results Influence Decisions]] → [[Reducing Health Misinformation in Search]]. The same problem in generated text: [[Limitations of Large Language Models]].

## Reading the Notes

- **Quick review**: read only the **Core Idea** at the top of each note, following the order in each topic map. Open the rest of a note when the core idea is not enough.
- `Supplementary` callouts (collapsed, click to open) mark added examples or inferences that are **not** in the lecture notes.
- `Source note` callouts mark apparent errors or ambiguities in the lecture notes.
- Short connecting remarks in **Intuition** and **Connections** sections are interpretation, meant to link ideas across lectures.

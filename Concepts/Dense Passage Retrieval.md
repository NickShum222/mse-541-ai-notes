---
tags:
  - concept
aliases:
  - DPR
  - Hard Negatives
---

# Dense Passage Retrieval

## Core Idea

**DPR** is a [[Bi-Encoders and Dense Retrieval|bi-encoder]] that learns embeddings specifically for query-passage relevance. Its two distinguishing choices are separate encoders for queries and passages, and training on **hard negatives**.

## Architecture

Unlike [[Sentence-BERT]], DPR uses **two independent BERT encoders**.

```
Query ─────► Query BERT ─────► q

Passage ───► Passage BERT ───► d

              Score = q · d
```

- The query encoder produces query embeddings; the passage encoder produces passage embeddings.
- Uses the `[CLS]` output from each encoder.
- Trained to make relevant query-passage pairs have high dot-product scores.

**Training data**: open-domain question-answering datasets such as Natural Questions, TriviaQA, WebQuestions, CuratedTREC, and SQuAD, using Wikipedia passages.

## Intuition for Two Encoders

Two sentences being compared for similarity play the same role, so sharing weights makes sense. A short question and the passage that answers it do not. Separate encoders let each side specialize.

> [!note]- Supplementary
> The lecture notes state that the encoders are independent but not why. This reasoning is an addition.

## Hard Negatives

Non-relevant passages that appear highly relevant to simpler retrieval methods.

DPR trains with:

- Positive passages containing relevant information.
- High-ranked but non-relevant passages retrieved by [[BM25]].
- Relevant passages from other questions in the same training batch, as additional negatives.

Example, query `financial banks`:

- BM25 may retrieve documents about riverbanks because of lexical matching.
- DPR learns to distinguish the intended meaning using context.

Hard negatives teach dense retrievers to recognize the relevance mistakes that lexical matching makes. A random negative is too easy: telling a banking question apart from a recipe teaches nothing about riverbanks. [[Word2Vec]], which only needs general word similarity, gets by with frequency-sampled negatives.

## Connections

- Having learned from BM25's mistakes, DPR makes different ones, which is why combining the two works well: [[Hybrid Retrieval]].

## Source

- [[Lecture Notes#DPR: Dense Passage Retrieval]]

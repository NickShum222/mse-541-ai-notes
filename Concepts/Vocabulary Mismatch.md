---
tags:
  - concept
aliases:
  - Vocabulary Mismatch Problem
---

# Vocabulary Mismatch

## Core Idea

Different people use different words to describe the same information. If the searcher's words differ from the words used to represent a relevant document, the document is not found even though it exists.

## Intuition

Matching happens on words, but relevance is about meaning. Any system that matches exact terms inherits this gap.

Original example from [[Library Indexes and Catalogs|subject catalogs]]: a patron searches for "shark attacks", but the librarian indexed the relevant book under "sharks".

The problem also arises when the searcher is in an [[Information Needs and Anomalous State of Knowledge|anomalous state of knowledge]] and does not know the right term at all.

## The First Fix and Its Cost

A librarian can add more subject cards per book:

- **More subject cards**: higher chance of finding relevant books, but more irrelevant matches.
- **Fewer subject cards**: fewer irrelevant matches, but relevant books may be missed.

Every fix for vocabulary mismatch widens what counts as a match, so every fix sits on the [[Precision and Recall]] trade-off.

## How the Course Attacks It

This is the most frequently recurring problem in the course. Each lecture's technique can be read as another answer to it:

| Technique | How it bridges the gap | Cost or limit |
| --- | --- | --- |
| Synonyms and stems ([[Cranfield Experiments]], [[Stemming]]) | Conflates word forms such as `run, ran, running` | Wrong conflations (`organizer → organ`) hurt precision |
| Downcasing ([[Tokenization]]) | `USA` matches `usa` | Loses `CAT` vs `cat` |
| Greek-letter replacement and compound tokens ([[Tokenization Scheme Experiments]]) | `κ` matches `kappa`; `U.S.A.` matches `usa` | Needs domain-specific rules |
| [[Relevance Feedback]] | User marks relevant results; engine refines the query with their vocabulary | Needs user effort |
| [[Pseudo-Relevance Feedback]], e.g. [[RM3]] | Assumes the top results are relevant and adds their words to the query | Can drift off topic and hurt some queries |
| [[Bi-Encoders and Dense Retrieval\|Dense retrieval]] | Compares learned meaning vectors, so `petrol` retrieves `gasoline` | Loses exact-match information |
| [[Hybrid Retrieval]] | Fuses exact matching with semantic matching | Runs two retrievers |

[[Word Embeddings]] are the conceptual turning point: lexical methods treat `big` and `large` as unrelated identifiers, and embeddings give them nearby vectors.

## Source

- [[Lecture Notes#Vocabulary Mismatch]]
- [[Lecture Notes#The Key Problem: Vocabulary Mismatch]]
- [[Lecture Notes#Increasing Subject Cards]]
- [[Dec 3#Pseudo-relevance feedback]]

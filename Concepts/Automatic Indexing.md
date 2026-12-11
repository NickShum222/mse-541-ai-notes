---
tags:
  - concept
aliases:
  - Manual Indexing
  - Weighted Terms
  - Set-Based Retrieval
  - Ranked Retrieval
---

# Automatic Indexing

## Core Idea

Let the computer choose a document's index terms from the document's own words, instead of having a human assign them. Then replace the yes/no decision "is this word an index term?" with a **weight**, which turns each document into a vector and turns retrieval into ranking.

## Manual vs Automatic

| Manual Indexing | Automatic Indexing |
| --- | --- |
| Humans select index terms | Computers select index terms |
| Requires manual effort | Enables automated document representation |

The [[Cranfield Experiments]] showed that single words from the documents work about as well as the human-assigned terms of [[Library Indexes and Catalogs|subject catalogs]], which is what makes this approach legitimate.

## The Problem with Indexing Every Word

- Common words like "the" and "of" appear in nearly every document.
- A document that mentions a subject once is not necessarily *about* that subject.
- Treating all words equally produces many irrelevant matches.

## Weighted Terms and Vector Representation

Instead of deciding whether a word is included (0 or 1), assign each word a **weight**:

- High weight: the document is strongly associated with the word.
- Low weight: the word is barely relevant to the document.
- Each document becomes a vector of word weights.
- Vectors can be compared mathematically, including through the dot product.

The two problems above map directly onto the two classic weights in [[TF-IDF]]: inverse document frequency discounts words that appear everywhere, and term frequency separates a passing mention from a real topic. The vector view is formalized in the [[Vector Space Model]] and generalized in [[Ranking as a Dot Product]].

## Set-Based vs Ranked Retrieval

- **Set-based retrieval** returns a set of matching documents.
- **Ranked retrieval** orders documents by estimated relevance.

Binary index terms can only produce a set: a document matches or it does not. Weights produce scores, and scores produce an order.

The basic [[Precision and Recall]] definitions assume a set. Ranked retrieval uses modified versions, see [[Precision and Recall at Rank N]].

## Source

- [[Lecture Notes#Automatic Indexing]]
- [[Lecture Notes#Weighted Terms and Vector Representation]]
- [[Lecture Notes#Set-Based vs. Ranked Retrieval]]

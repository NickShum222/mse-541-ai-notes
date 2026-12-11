---
tags:
  - concept
aliases:
  - Inverted Indexes
  - Postings List
  - Lexicon
  - In-Memory Inversion
---

# Inverted Index

## Core Idea

A map from each term to the documents that contain it.

- A document tells us which terms occur in it.
- An inverted index tells us which documents contain each term.

Its purpose is **computational efficiency, not ranking quality**. It makes term frequencies and document frequencies cheap to retrieve, and lets the engine score only documents that contain at least one query term.

## Intuition

Ranking functions such as [[TF-IDF Ranking Function|TF-IDF]] and [[BM25]] sum over terms in $Q \cap D$. A document sharing no term with the query scores zero. So the only documents worth touching are those on the postings lists of the query terms, which is usually a tiny fraction of the collection.

This works because term vectors are **sparse**: each document contains a small part of the vocabulary. Dense embedding vectors are nonzero almost everywhere, which is why [[Bi-Encoders and Dense Retrieval#Approximate Nearest Neighbour (ANN) Search|dense retrieval needs ANN search]] instead.

## Postings List

A postings list holds the document IDs and term frequencies for one token.

- Includes only documents containing the term.
- Sorted by ascending document ID.
- Stored as alternating `(document ID, term frequency)` pairs.

```
Term: petrol

[3, 1, 12, 1, 67, 3, 223, 1, 5002, 6]
```

- Document 3 contains `petrol` once.
- Document 67 contains it three times.
- Document 5002 contains it six times.

The length of the list (in pairs) is the term's document frequency $n$, the quantity IDF needs.

**Why sort by document ID?**

1. Enables efficient merging and processing of postings lists, see [[Document-at-a-Time and Term-at-a-Time Scoring]].
2. Supports compression using differences between consecutive IDs, see [[Postings Compression]].

## On-Disk File Structure

The course uses three files:

| File | Purpose |
| --- | --- |
| `lexicon.txt` | Maps tokens to unique integer IDs |
| `index-offsets.bin` | Stores byte offsets for each token's postings list |
| `index.bin` | Stores postings as document ID and term frequency pairs |

**Retrieving a postings list for a token**

1. Look up its integer ID in the in-memory lexicon.
2. Retrieve its starting and ending offsets.
3. Calculate the postings list length.
4. Seek to the starting offset in `index.bin`.
5. Read the postings into memory.

This offsets-plus-data layout is the same one the [[Document Store]] uses for documents.

## Building the Index

The course builds the index entirely in memory (**in-memory inversion**) before writing it to disk.

Two structures:

- **Lexicon**: dictionary mapping each token string to a unique token ID.
- **Inverted index**: list of postings lists, indexed by token ID.

Construction:

1. Process documents sequentially.
2. Tokenize each document and count its term frequencies ([[Text Processing Pipeline]]).
3. For each unique token:
    - Assign a new token ID if it has not been seen.
    - Create an empty postings list for new tokens.
4. Append `(document ID, term frequency)` to the token's postings list.
5. Write the lexicon, postings, and offsets to disk.

Because documents are processed in ID order, each postings list comes out already sorted by document ID. New token IDs are assigned on the fly because the vocabulary never stops growing ([[Heaps' Law]]).

> [!note]- Supplementary
> The remarks that list length equals document frequency and that sequential processing yields sorted lists are not stated in the lecture notes. They follow from the structure described.

## Source

- [[Lecture Notes#Inverted Indexes]]
- [[Lecture Notes#Inverted Index File Structure]]
- [[Lecture Notes#Building the Inverted Index]]

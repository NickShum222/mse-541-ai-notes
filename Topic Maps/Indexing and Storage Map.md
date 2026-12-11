---
tags:
  - moc
---

# Indexing and Storage Map

The data structures that make search fast. Nothing here changes *which* document is best; it changes how quickly you find out.

## Learning Order

**What the text looks like**

1. [[Zipf's Law]]: a few words dominate, most are rare.
2. [[Heaps' Law]]: the vocabulary never stops growing.

**The structures**

3. [[Inverted Index]]: term → documents. Postings lists, files on disk, and how to build it.
4. [[Postings Compression]]: store gaps, not IDs.
5. [[Document Store]]: document ID → the document, for display.

**Using them**

6. [[Document-at-a-Time and Term-at-a-Time Scoring]]: two ways to walk the postings and get the same scores.
7. [[Distributed Retrieval]]: splitting the work across machines.

## How It Fits Together

```mermaid
graph LR
    Q["Query tokens"] --> I["Inverted index"]
    I --> S["DAAT or TAAT scoring"]
    S --> T["Top-ranked document IDs"]
    T --> D["Document store"]
    D --> R["Titles and snippets"]
```

The inverted index works because each document contains only a sliver of the vocabulary, so a query touches few documents. Sorting postings by document ID pays off twice: lists can be merged in step (DAAT) and stored as small gaps. The index and the document store share one layout: a flat data file plus a file of offsets.

## Principles

- The inverted index is about efficiency, not ranking quality.
- Sparsity is what makes it work. Dense vectors need a different structure, see [[Bi-Encoders and Dense Retrieval]].
- Compression can make things faster, not only smaller.

## Where Next

- [[Text Processing Map]]: where the tokens come from.
- [[Ranking Models Map]]: the scores being accumulated.
- [[Search Result Presentation Map]]: what the document store feeds.

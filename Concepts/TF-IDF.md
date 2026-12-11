---
tags:
  - concept
aliases:
  - Term Frequency
  - Inverse Document Frequency
  - TF
  - IDF
  - Document Frequency
---

# TF-IDF

## Core Idea

Weight a term in a document by two things multiplied together:

- **Term frequency (TF)**: how often the term occurs *in this document*.
- **Inverse document frequency (IDF)**: how rare the term is *across the collection*.

$$
TF\text{-}IDF(w,d) = TF(w,d) \times IDF(w)
$$

It turns raw text into weighted document representations automatically, which is what [[Automatic Indexing]] needed.

## Intuition

Words distribute across documents in two different ways:

- **Common words** (`the`, `of`) appear relatively uniformly across documents.
- **Bursty words** (`petrol`) appear frequently in certain documents and rarely in others.

Two insights follow:

1. A word appearing frequently in a document suggests the document is about that word. → TF
2. A word appearing in very few documents is more useful for telling documents apart. → IDF

Neither works alone. TF alone is dominated by common words. IDF alone ignores the document.

## Term Frequency (TF)

The number of times a term appears in a specific document.

- Higher TF suggests the document is more strongly associated with the term.
- Common words can have high TF without being meaningful.

## Inverse Document Frequency (IDF)

Measures how useful a term is for distinguishing documents, based on how many documents contain it.

$$
IDF(w) = \log\left( \frac{N}{n} \right)
$$

- $N$: total number of documents
- $n$: number of documents containing the term (**document frequency**)

Interpretation:

- High IDF: the term appears in few documents and is more discriminative.
- Low IDF: the term appears in many documents and is less useful.

### IDF variants used in the course

| Where | Formula | Note |
| --- | --- | --- |
| Basic definition | $\log\left(\frac{N}{n}\right)$ | Zero for a term in every document |
| [[TF-IDF Ranking Function]] | $\ln\left(1+\frac{N}{n}\right)$ | Always positive |
| [[BM25]] (original, course board formula) | $\log\left(\frac{N-n+0.5}{n+0.5}\right)$ | Negative when $n > N/2$ |
| Lucene | $\log\left(1+\frac{N-n+0.5}{n+0.5}\right)$ | Smoothing handles zero counts; never negative |

> [!warning] Source note
> The lecture notes introduce IDF with the label "IDK", evidently a typo for IDF. The notes also use several different IDF formulas in different lectures without comparing them; the table above collects them. They all decrease as $n$ grows, so they express the same idea.

## Example

On Barack Obama's Wikipedia page:

- TF alone ranks common terms like `the`, `of`, and `http` highly.
- TF-IDF instead emphasizes `obama`, `barack`, `senate`, and `chicago`.

## Connections

- The uneven word frequencies that make IDF necessary are described by [[Zipf's Law]]. IDF is a soft, automatic alternative to [[Stopword Removal]].
- Used as weights inside a dot product, TF-IDF becomes a ranker: [[TF-IDF Ranking Function]]. [[BM25]] keeps both signals and reshapes TF with [[Term Frequency Saturation]] and [[Document Length Normalization]].
- TF and IDF count identical tokens only. They cannot see that two different words mean the same thing, which is the limitation [[Word Embeddings]] address.

## Source

- [[Lecture Notes#Term Frequency (TF) and Inverse Document Frequency (IDF)]]

---
tags:
  - concept
aliases:
  - Zipfian Distribution
  - Word Frequency Distribution
  - Term Statistics
---

# Zipf's Law

## Core Idea

Word frequencies follow a **Zipfian distribution**: a few words appear extremely often, and most words appear rarely, forming a long tail. On a log-log plot, word frequency against rank is approximately a straight line.

## Basic Term Statistics

- **Vocabulary**: the set of unique tokens in a document collection.
- **Collection length**: the total number of token occurrences, including duplicates.
- **Word probability**: how frequently a word appears in the collection.

$$
P(w|C) = \frac{Occurrences\ of\ w\ in\ C}{Total\ token\ occurrences\ in\ C}
$$

## General Observations

| Observation | Approximate value |
| --- | --- |
| Top 2 words (`the`, `of`) | 10% of occurrences |
| Top 6 words | 20% of occurrences |
| Top 50 words | 40% of occurrences |
| Words appearing only once | 50% of vocabulary |

## Why It Matters

The two ends of the distribution each cause a design decision:

- **The head** (very frequent words) carries little information about what any one document is about. This motivates [[Stopword Removal]] and the down-weighting of common terms by [[TF-IDF#Inverse Document Frequency (IDF)|IDF]].
- **The tail** (half the vocabulary appears once) means the vocabulary is large and keeps growing, which is quantified by [[Heaps' Law]].

It also shapes the data structures. In an [[Inverted Index]], frequent words have long postings lists whose document IDs are close together, so the gaps are small numbers. [[Postings Compression]] exploits exactly that.

The same skew shows up in neural training. [[Word2Vec]] samples negative examples by word frequency raised to the power $\frac{3}{4}$, specifically to give rare words a better chance than their raw Zipfian frequency would.

## Source

- [[Lecture Notes#Term Statistics]]
- [[Lecture Notes#Word Frequency Distribution (Zipf's Law)]]

---
tags:
  - concept
aliases:
  - Stopwords
  - Stop Words
---

# Stopword Removal

## Core Idea

**Stopwords** are common words that generally carry little meaning (`a`, `the`, `of`). Removing them is an optional stage of the [[Text Processing Pipeline]] that saves space and time, at the risk of deleting words the user actually needed.

## Intuition

[[Zipf's Law]] explains why this is tempting: the two most common words alone account for about 10% of all token occurrences, and the top 50 for about 40%. Dropping a short list of words removes a large share of the index.

It also explains why it is less necessary than it looks. Words that appear in almost every document get a very low [[TF-IDF#Inverse Document Frequency (IDF)|IDF]], so a good ranking function already nearly ignores them.

## Key Details

- Stopword lists vary in size, from roughly 35 to over 400 words.
- Large lists may overfit to specific datasets and hurt performance on new collections.

**Advantages**

- **Storage**: reduces index size by eliminating frequently occurring words.
- **Speed**: avoids processing common words during retrieval.
- **Quality**: can improve ranking when the algorithm struggles with frequent words.

**Disadvantages**

- May remove words essential to the information need.
- `vitamin A` → `vitamin`
- `The The` (band) → no meaningful identifying terms left.

## Modern Approach

- Keep stopwords **in the index**, because storage is affordable.
- Optionally remove them **from queries** when appropriate, to improve retrieval efficiency.
- Keeping them indexed lets a search include stopwords when it needs to.

## Evidence

In the [[Tokenization Scheme Experiments]], adding stopword removal to the baseline (LLSW) improved MAP by 3%, a statistically significant gain.

## Connections

- [[Byte Pair Encoding]] pipelines for neural models do not remove stopwords.

## Source

- [[Lecture Notes#Stopword Removal]]
- [[Lecture Notes#Pipeline Components]]

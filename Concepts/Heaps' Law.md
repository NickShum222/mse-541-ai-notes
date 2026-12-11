---
tags:
  - concept
aliases:
  - Vocabulary Growth
---

# Heaps' Law

## Core Idea

As a collection grows, its vocabulary keeps growing too, but at a decreasing rate. It never levels off.

## Mathematical Formulation

$$
V = kL^\beta
$$

- $V$: vocabulary size
- $L$: collection length (total token occurrences)
- $k$: typically 10 to 100
- $\beta$: approximately 0.5

With $\beta \approx 0.5$, vocabulary grows roughly with the square root of collection length.

> [!note]- Supplementary
> Worked illustration, not from the lecture: with $k = 50$ and $\beta = 0.5$, a collection of $10^6$ tokens has about $50 \times 1000 = 50{,}000$ distinct tokens, and one of $10^8$ tokens has about $500{,}000$. A hundredfold larger collection has a tenfold larger vocabulary.

## Intuition

New documents keep bringing new names, numbers, misspellings, and coinages. [[Zipf's Law]] already says half the vocabulary occurs only once, so there is always a supply of words not yet seen.

## Why It Matters

Retrieval systems must adapt dynamically rather than rely on a fixed vocabulary.

- The course [[Tokenization|tokenizer]] has an unbounded vocabulary, and [[Inverted Index#Building the Index|index construction]] assigns a new token ID whenever an unseen token appears.
- Neural models cannot work this way: their embedding tables need a fixed size. [[Byte Pair Encoding]] is the response, a fixed vocabulary of subword pieces that can still spell any new word.

## Source

- [[Lecture Notes#Vocabulary Growth (Heaps' Law)]]

---
tags:
  - moc
---

# Text Processing Map

How raw text becomes the tokens a search engine matches on. These choices are made before any ranking happens, yet they can move retrieval quality by 20 to 30%.

## Learning Order

**Foundation**

1. [[Text Processing Pipeline]]: the stages, and the rule that queries and documents must be processed identically.
2. [[Tokenization]]: the course scheme (lowercase, split on non-alphanumerics).

**Optional stages**

3. [[Stopword Removal]]: saves space and time, risks losing `vitamin A`.
4. [[Stemming]]: gains recall, risks `organizer → organ`.

**Evidence and alternatives**

5. [[Tokenization Scheme Experiments]]: how much each choice is worth, measured.
6. [[Byte Pair Encoding]]: the subword approach used by neural models.

## How It Fits Together

Each stage decides which strings are treated as the same. Merging more strings raises recall and threatens precision. Compound tokenization escapes the choice by indexing both the parts and the whole. BPE answers a different question: not "what should match?" but "how do I fit all text into a fixed vocabulary?"

## Principles

- Process queries and documents identically.
- The simple course tokenizer is a solid baseline; whitespace-only splitting is a serious mistake.
- The right tokenizer depends on the consumer: words for lexical retrieval, subwords for neural networks.

## Where Next

- [[Foundations of Information Retrieval Map]]: the [[Vocabulary Mismatch]] and [[Precision and Recall]] ideas this map relies on.
- [[Indexing and Storage Map]]: what happens to the tokens.
- [[Neural Retrieval Map]]: where BPE tokens go.
- [[Evaluation Map]]: reading the experiment table needs MAP and statistical significance.

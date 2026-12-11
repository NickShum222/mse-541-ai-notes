---
tags:
  - concept
aliases:
  - Embeddings
  - Embedding
  - Dense Vectors
---

# Word Embeddings

## Core Idea

Represent words as numerical vectors in a shared space, so that similar words have similar vectors. Meaning becomes something a machine can compute with.

## The Limitation They Address

Traditional methods like [[BM25]] treat words as **unique identifiers**.

- Words are represented as token IDs.
- The system can count occurrences, calculate TF-IDF, and match identical terms.
- It cannot directly capture relationships between different words.

Example: `big` and `large` have similar meanings, but term matching treats them as completely different tokens.

This is [[Vocabulary Mismatch]] at its root. In the language of the [[Vector Space Model#Term Independence Assumption]], every word is an axis at right angles to every other, so the similarity between two different words is always zero.

## What Embeddings Offer

- Similar words should have similar vectors.
- Vector operations capture relationships beyond exact matches.
- The goal is to represent useful aspects of word meaning mathematically.

Where the vectors come from is the next question. All the answers in the course rest on the [[Distributional Hypothesis and Co-occurrence Matrices|distributional hypothesis]]: learn meaning from surrounding words. [[Word2Vec]] is the first successful dense version.

## From Tokens to Embeddings

Modern language models operate on embeddings, not raw token IDs.

```mermaid
graph TD
    A["Raw text"] --> B["Tokenization (e.g. BPE)"]
    B --> C["Token IDs"]
    C --> D["Embedding lookup"]
    D --> E["Dense vectors"]
    E --> F["Neural network processing"]
```

- Each token is converted into a vector.
- Neural networks perform mathematical operations on these vectors.
- The embedding space provides useful relationships for predicting language.

Modern models generally learn their own embeddings during training rather than using Word2Vec embeddings directly. The lookup table needs a fixed number of rows, which is why these models use [[Byte Pair Encoding]] or a similar fixed vocabulary.

## Static vs Contextual

| | Static (Word2Vec) | Contextual ([[BERT]]) |
| --- | --- | --- |
| Vector for a word | One, always the same | Depends on the surrounding text |
| `bank` in "river bank" and "bank loan" | Same vector | Different vectors |

> [!note]- Supplementary
> The lecture notes state the static/contextual difference. The `bank` row is an added illustration, in the spirit of their `financial banks` example for DPR.

## Source

- [[Lecture Notes#From Word Identifiers to Word Embeddings]]
- [[Lecture Notes#Embeddings in Large Language Models]]

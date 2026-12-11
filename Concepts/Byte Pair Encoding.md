---
tags:
  - concept
aliases:
  - BPE
  - Subword Tokenization
---

# Byte Pair Encoding

## Core Idea

A **subword** tokenization technique used in LLMs. It learns a fixed-size vocabulary by repeatedly merging the most frequent pair of adjacent tokens. Common words end up as one token; rare words are spelled out from several reusable pieces.

- Originally developed as a compression algorithm.
- Identifies frequently occurring byte sequences and replaces them with tokens.
- Works on any language with the same byte-level approach.

## Intuition

A neural network needs a fixed list of possible inputs and outputs. Words do not provide one, because the vocabulary keeps growing ([[Heaps' Law]]). BPE fixes the size in advance (often around 50,000 to 100,000 tokens) and guarantees that any string can still be written, since it can always fall back to smaller pieces.

## Training Process

1. **Normalization**: standardize character representations (e.g. Unicode variations).
2. **Pre-tokenization**: lowercase and split on whitespace (in the lecture's example).
3. **Initialize vocabulary**: start with individual characters (bytes in actual BPE).
4. **Count adjacent token pairs**: find the most frequent pair within words.
5. **Merge the most frequent pair** into a new token.
6. **Repeat** until the desired vocabulary size is reached.

## Example

Training corpus:

```
run  runs  runner  sun  sunny  runny
```

Initial vocabulary:

```
r, u, n, s, e, y
```

Merge 1: `u + n → un` (6 occurrences)

```
r un
r un s
r un n e r
s un
s un n y
r un n y
```

Merge 2: `r + un → run` (4 occurrences)

Merge 3: `run + n → runn`

Final vocabulary after three merges:

```
e, n, r, s, u, y, un, run, runn
```

## Tokenizing New Text

- New text gets the same normalization and pre-tokenization.
- Words are divided into subwords using the trained vocabulary.

Example (GPT-3 tokenizer):

```
Input:  MSE 541 is great!

Tokens: M | SE | ␣5 | 41 | ␣is | ␣great | !
```

- 7 tokens from 17 characters.
- Spaces and punctuation are preserved, which lets a language model reconstruct and generate complete text.

## BPE vs the Course Tokenizer

| BPE | Course [[Tokenization\|tokenizer]] |
| --- | --- |
| Fixed vocabulary size | Unbounded vocabulary |
| Produces subword tokens | Produces word-like tokens |
| Designed for neural network compatibility | Used for traditional document retrieval |
| Can preserve punctuation and spaces | Removes non-alphanumeric characters |

BPE generally skips [[Stopword Removal]] and [[Stemming]]. It learns recurring word components, including stems and endings, as separate tokens, so it handles many word variations through subword splitting rather than explicit stemming. In the example above, `run` becomes a shared piece of `runs` and `runner` without any stemming rule.

## Connections

- BPE token IDs are the input to the embedding lookup in [[Word Embeddings#From Tokens to Embeddings]], and so to [[BERT]] and [[Decoder Language Models]].
- BPE can be used with [[BM25]], but the lecture does not recommend it over a carefully designed retrieval tokenizer. Traditional word-based tokenization can perform better for conventional retrieval.

## Source

- [[Lecture Notes#Byte Pair Encoding (BPE)]]
- [[Lecture Notes#Subword Tokenization vs. Traditional Processing]]

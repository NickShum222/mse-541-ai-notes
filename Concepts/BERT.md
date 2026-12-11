---
tags:
  - concept
aliases:
  - Contextual Embeddings
  - CLS Token
---

# BERT

## Core Idea

**BERT** is a transformer-based language model that learns **contextual** representations of text. It reads a whole sequence at once and outputs one vector per token, where each vector reflects the surrounding text.

## Input Structure

```
[CLS] token₁ token₂ ... tokenₙ [SEP]
```

- **[CLS]**: special token at the beginning, used for sequence-level classification.
- **[SEP]**: separates text segments.
- **Input limit**: 512 tokens, including special tokens.

Each token's input representation combines three embeddings:

| Embedding | Purpose |
| --- | --- |
| Token | Represents the token itself |
| Positional | Represents the token's position |
| Segment | Identifies segment A or B |

BERT learns its own token embeddings during training.

## Contextual Processing

- Tokens pass through multiple transformer layers.
- Each token's representation can incorporate information from the **entire sequence**, both before and after it.
- The final output is a context-dependent vector for each token position.

Unlike static [[Word Embeddings]] such as [[Word2Vec]], the vector for a word changes with the text around it.

## Intuition

The `[CLS]` token stands for no word, so its output vector is free to summarize the whole sequence. That gives BERT two kinds of output: per-token vectors, and one vector for the entire input.

## How Retrieval Uses BERT

What you feed in and which output you read determine the kind of retriever:

| Use | Input | Output used |
| --- | --- | --- |
| [[Cross-Encoders\|Cross-encoder]] | `[CLS] Query [SEP] Passage [SEP]` | `[CLS]` → relevance score |
| [[Dense Passage Retrieval\|DPR]] | Query and passage in separate BERTs | `[CLS]` from each → dot product |
| [[Sentence-BERT]] | Each sentence separately, shared weights | Mean of token vectors → cosine |

## Connections

- How the model gets its language knowledge and is adapted to tasks: [[BERT Pre-Training and Fine-Tuning]].
- BERT is an **encoder**: it represents text but does not generate it. The contrast with GPT-style models is in [[Decoder Language Models#Encoders vs Decoders]].
- The 512-token limit forces long documents to be chunked, see [[Cross-Encoders#Handling Long Documents]].

## Source

- [[Lecture Notes#Introduction to BERT]]
- [[Lecture Notes#BERT Recap]]

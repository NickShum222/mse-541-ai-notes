---
tags:
  - concept
aliases:
  - SBERT
  - Pooling Methods
  - Mean Pooling
  - Softmax
---

# Sentence-BERT

## Core Idea

Sentence-BERT fine-tunes [[BERT]] to produce meaningful **sentence embeddings** that can be compared directly using vector similarity. Unlike a [[Cross-Encoders|cross-encoder]], it processes the two sentences separately, so it is a [[Bi-Encoders and Dense Retrieval|bi-encoder]].

## Architecture

```
Sentence A ──► BERT ──► Pooling ──► u

Sentence B ──► BERT ──► Pooling ──► v

                  (u, v, |u-v|)
                        ↓
                 Softmax Classifier
                        ↓
          Entailment / Contradiction / Neutral
```

- Both branches use the **same BERT network with shared weights**.
- Each sentence produces an embedding.
- The embeddings are combined for classification.

## Pooling Methods

BERT outputs one contextual vector per token. Pooling converts these into one sentence vector. (Unrelated to [[Pooling|TREC pooling]].)

| Method | Description |
| --- | --- |
| CLS pooling | Use the final `[CLS]` embedding |
| Mean pooling | Average all token output embeddings |
| Max pooling | Take the maximum value of each dimension across tokens |

**Default configuration**: mean pooling.

## Training

The classifier receives

$$
x=[u,v,|u-v|]
$$

- $u$, $v$: embeddings of sentences A and B
- $|u-v|$: element-wise absolute difference

and predicts entailment, contradiction, or neutral. Including $|u-v|$ is critical to the model's effectiveness.

The classifier computes logits:

$$
z=Wx + b
$$

converts them into probabilities:

$$
\text{softmax}(z)_i=\frac{e^{z_i}}{\sum_j e^{z_j}}
$$

and trains with cross-entropy loss, where $p_{y}$ is the predicted probability of the correct class:

$$
L=-\log(p_y)
$$

## Inference

The classifier is discarded. Sentences are encoded separately and compared using [[Cosine Similarity]]:

$$
\text{sim}(A,B)=\frac{u\cdot v}{|u||v|}
$$

> [!warning] Source note
> The lecture notes say "at interference time". Read here as "inference time".

## Intuition

The classifier is scaffolding. $|u-v|$ makes the *distance* between the two embeddings visible to it, so the easiest way to classify well is to place sentences with related meanings close together. Once the space is arranged that way, plain cosine is enough. [[Word2Vec]] uses the same trick: train a classifier, keep the vectors.

## Connections

- [[Dense Passage Retrieval]] is also a bi-encoder but is trained for query-passage relevance rather than sentence similarity, with two separate encoders.
- The same softmax, with an added temperature, picks the next token in an LLM: [[Temperature and Token Sampling]].

## Source

- [[Lecture Notes#Sentence-BERT (SBERT)]]

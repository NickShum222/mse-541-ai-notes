---
tags:
  - concept
aliases:
  - Masked Language Modeling
  - MLM
  - Next Sentence Prediction
  - NSP
  - Pre-Training
  - Fine-Tuning BERT
---

# BERT Pre-Training and Fine-Tuning

## Core Idea

[[BERT]] is trained in two phases:

- **Pre-training**: learns general language patterns from large amounts of text.
- **Fine-tuning**: adapts the pre-trained model to a specific task using labelled examples.

Fine-tuning reuses BERT's learned representations instead of training a new language model from scratch.

## Pre-Training Task 1: Masked Language Modeling (MLM)

Predict selected tokens using their surrounding context.

```
Original: a spoonful of apricot jam

Masked:   a spoonful of [MASK] jam

Target:   apricot
```

During training, **15% of token positions** are selected for prediction. Of those selected positions:

| Treatment | Percentage |
| --- | --- |
| Replace with `[MASK]` | 80% |
| Replace with a random token | 10% |
| Keep the original token | 10% |

- The model predicts the original tokens at the selected positions.
- Training uses **cross-entropy loss** on those positions only.
- BERT can use context from both before and after the selected token.
- The network's parameters are updated through backpropagation.

> [!note]- Supplementary
> Why not mask all of them? The notes do not say. The usual explanation is that `[MASK]` never appears in real text, so the 10% random and 10% unchanged cases push the model to build good representations for ordinary tokens too.

## Pre-Training Task 2: Next Sentence Prediction (NSP)

Learn whether two text segments are consecutive.

```
[CLS] Segment A [SEP] Segment B [SEP]
```

- 50% of examples: B actually follows A.
- 50% of examples: B is randomly selected.
- Predict **IsNext** or **NotNext** using the CLS output.

## Fine-Tuning for Classification

1. Feed the input sequence through BERT.
2. Extract the final `[CLS]` embedding.
3. Pass it through a classification layer.
4. Predict the class.
5. Calculate the error and update the network through backpropagation.

Example: classifying emails as spam or non-spam.

## Intuition

Pre-training needs no human labels, so it can use enormous amounts of text. Labelled data is scarce, so it is saved for the last step.

NSP and relevance ranking have the same shape: two texts in, one yes/no from `[CLS]`. Replace "does B follow A?" with "is this passage relevant to this query?" and you have the monoBERT [[Cross-Encoders|cross-encoder]].

## Connections

- MLM is [[Word2Vec]]'s idea, predicting words from context to get free training labels, applied to full sequences.
- [[Decoder Language Models]] use next-token prediction instead, seeing only the preceding context. [[Fine-Tuning Large Language Models]] follows the same two-phase recipe.

## Source

- [[Lecture Notes#Masked Language Modeling (MLM)]]
- [[Lecture Notes#Masking Strategy]]
- [[Lecture Notes#BERT Pre-Training]]
- [[Lecture Notes#Fine-Tuning BERT for Classification]]

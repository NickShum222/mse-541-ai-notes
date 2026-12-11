---
tags:
  - concept
aliases:
  - Large Language Models
  - LLM
  - GPT
  - Next-Token Prediction
  - Causal Self-Attention
  - Context Window
---

# Decoder Language Models

## Core Idea

GPT-style large language models are **decoders**: given the tokens so far, predict the next one, append it, and repeat. Everything they produce comes out of this loop.

## Next-Token Prediction

```
Input:  token₁ token₂ token₃
                   ↓
          Predict token₄
                   ↓
Input:  token₁ token₂ token₃ token₄
                   ↓
          Predict token₅
                   ↓
                  ...
```

- Each predicted token is appended to the context.
- The process repeats to generate longer text.
- **Causal self-attention** prevents tokens from attending to future positions.

## Encoders vs Decoders

| Encoder ([[BERT]]) | Decoder (GPT) |
| --- | --- |
| Learns contextual text representations | Generates text sequentially |
| Uses bidirectional self-attention | Uses causal self-attention |
| Can attend to all input tokens | Attends only to current and preceding tokens |
| Trained using masked language modeling | Trained using next-token prediction |

The original Transformer architecture combined an encoder and a decoder, but GPT-style models use **decoder-only architectures**.

## Intuition

The attention pattern follows from the training task. To fill in a blank, it helps to see both sides. To predict the next token, seeing it would be cheating, so the future must be hidden. That is why encoders suit representing and scoring text ([[Cross-Encoders]], [[Bi-Encoders and Dense Retrieval]]) and decoders suit writing it.

## Context Windows

**Context window**: the maximum number of tokens the model can process within its context.

- Includes previous conversation and relevant instructions.
- May also contain retrieved documents and tool results.
- When the limit is reached, some information must be removed or truncated.

In [[Retrieval-Augmented Generation]], retrieved documents compete for this space, so good ranking decides what the model gets to read.

## Connections

- How one token is picked from the predicted probabilities: [[Temperature and Token Sampling]].
- How a text-continuer becomes an assistant: [[Fine-Tuning Large Language Models]].
- Predicting *likely* text is not the same as stating *true* text, the root of the [[Limitations of Large Language Models]].
- Tokens here are subwords from [[Byte Pair Encoding]], which keeps the spaces and punctuation needed to generate readable text.

## Source

- [[Lecture Notes#Large Language Models as Decoders]]

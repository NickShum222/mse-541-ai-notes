---
tags:
  - concept
aliases:
  - Instruction Fine-Tuning
  - Constrained Decoding
  - Structured Outputs
  - System Prompt
  - Reasoning Models
---

# Fine-Tuning Large Language Models

## Core Idea

Pre-training on next-token prediction teaches a model to *continue* text. Further training and prompting shape how it *responds* to users.

## Instruction Following

- Pre-training teaches models to continue text.
- Instruction fine-tuning teaches them to respond to requests.
- Users can issue direct instructions rather than constructing text-completion patterns.

## Reasoning

- Models can be trained to generate intermediate reasoning before producing an answer.
- Intermediate generated tokens become part of the context for subsequent predictions.
- Some reasoning models use special tokens to separate reasoning from the final response.

This works because of the loop in [[Decoder Language Models#Next-Token Prediction]]: anything the model writes, it can then read.

## Structured Outputs

**Constrained decoding** restricts generated tokens so outputs follow a specified schema or grammar. For example, generating valid JSON:

1. Determine which tokens are syntactically valid next.
2. Set probabilities of invalid tokens to zero.
3. Select from the remaining valid tokens.
4. Repeat until the output is complete.

This enables reliable machine-readable outputs for APIs and tool calls. It guarantees the *form* of the output, not the truth of its contents.

## System Prompts

- Provide instructions and constraints before the user's message.
- Help define model behaviour and tool usage.
- Form part of the context used for generation.

## Reinforcement Learning

- Further trains models toward preferred behaviours.
- Helps improve instruction following, answer quality, and adherence to behavioural constraints.

## Which Ones Change the Model?

| Changes the weights | Acts at generation time |
| --- | --- |
| Instruction fine-tuning, reasoning training, reinforcement learning | System prompts, constrained decoding |

> [!note]- Supplementary
> The notes group all five under "fine-tuning". This split is an addition, and constrained decoding and system prompts are not fine-tuning in the strict sense.

## Connections

- Same two-phase recipe as [[BERT Pre-Training and Fine-Tuning]]: general language first, task behaviour second.
- Fine-tuning shapes behaviour, but is an impractical way to add private or recent facts. [[Retrieval-Augmented Generation]] supplies those in the context instead.

## Source

- [[Lecture Notes#Fine-Tuning Large Language Models]]

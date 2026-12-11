---
tags:
  - concept
aliases:
  - Hallucination
  - Hallucinations
  - Prompt Sensitivity
---

# Limitations of Large Language Models

## Core Idea

LLMs predict likely text from what is stored in their parameters. They can therefore be wrong, out of date, or uninformed while sounding confident. When internal knowledge is insufficient, they need reliable external evidence.

## Sensitivity to Prompting

Outputs depend heavily on the wording and framing of requests.

- Leading questions may influence responses.
- Different framings can produce different conclusions.
- For more reliable use, ask neutral questions and consider multiple perspectives.

## Hallucinations

**Hallucination**: a model generates plausible but incorrect information.

- Models predict likely text rather than directly verifying factual correctness.
- They may lack information about recent events.
- Fluent responses can appear trustworthy even when unsupported.

This follows from [[Decoder Language Models|next-token prediction]], which produces likely text, not verified text.

## Private Information

- Models may not have access to private organizational documents.
- Training a separate model on private information can be expensive and impractical.

## What Retrieval Fixes

| Limitation | Does [[Retrieval-Augmented Generation\|RAG]] help? |
| --- | --- |
| Outdated knowledge | Yes: retrieval can provide recent information |
| Missing private knowledge | Yes: supplies documents without retraining |
| Hallucination | Partly: claims can be checked against sources, but unsupported claims still occur |
| Prompt sensitivity | No: prompt design remains a research challenge in RAG |

## Connections

- A user who cannot tell correct from incorrect information may rate a wrong answer as useful. Gain-based measures have the same blind spot: [[Cumulative Gain#No Negative Gain]]. Studies of search show the harm is real: [[How Search Results Influence Decisions]].

## Source

- [[Lecture Notes#Limitations of Large Languages Models]]
- [[Lecture Notes#Why Use RAG?]]

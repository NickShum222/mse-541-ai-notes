---
tags:
  - moc
---

# Large Language Models and RAG Map

LLMs write fluently but do not check facts. Search engines find facts but do not write. RAG joins them, and the whole course comes together in its pipeline.

## Learning Order

**How LLMs work**

1. [[Decoder Language Models]]: predict the next token, append, repeat.
2. [[Temperature and Token Sampling]]: how the next token is picked.
3. [[Fine-Tuning Large Language Models]]: from continuing text to following instructions.

**Why they need retrieval**

4. [[Limitations of Large Language Models]]: hallucination, stale knowledge, no private data.
5. [[Retrieval-Augmented Generation]]: retrieve evidence, then generate from it.

**The open problem**

6. [[Evaluating RAG]]: no ranked list, no reusable judgments.

## How It Fits Together

Next-token prediction explains both the ability and the weakness: the model produces *likely* text, and likely is not the same as true. Retrieval puts evidence into the context window so that the likely continuation is also a supported one. That helps but does not guarantee correctness, so reports need verification, and judging them needs new evaluation methods.

## Where the Rest of the Course Appears in RAG

| RAG step | Draws on |
| --- | --- |
| LLM writes the query | [[Information Needs and Anomalous State of Knowledge]], [[Vocabulary Mismatch]] |
| First-stage retrieval | [[BM25]], [[Inverted Index]], [[Hybrid Retrieval]] |
| Re-ranking | [[Cross-Encoders]], [[Multi-Stage Retrieval]] |
| Choosing excerpts | [[Query-Biased Summaries]] |
| Judging the report | [[Relevance Judgments]], [[Offline Evaluation]] |

## Principles

- Temperature changes randomness, not knowledge.
- Retrieval grounds an answer; it does not guarantee a correct one.
- A citation is a claim of support, not proof of it.
- On topic is not the same as true, see [[Relevance vs Correctness]].

## Where Next

- [[Neural Retrieval Map]]: encoders, the other half of the transformer story.
- [[Evaluation Map]]: the methods RAG evaluation has to move beyond.
- [[User-Centred Evaluation Map]]: measuring time, which can also be applied to chat.
- [[Search Result Presentation Map]]: the traditional alternative to a generated answer.

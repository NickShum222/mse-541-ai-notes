---
tags:
  - concept
aliases:
  - RAG
  - Evidence-Based Generation
  - Closed-Book Generation
---

# Retrieval-Augmented Generation

## Core Idea

Retrieve relevant documents, put them in the LLM's prompt, and instruct it to answer from that evidence. RAG combines **fast retrieval, sophisticated re-ranking, and language generation** to produce more grounded responses.

## Pipeline

```mermaid
graph TD
    U["User chat request"] --> L1["LLM writes a keyword query"]
    L1 --> B["BM25: first-stage ranker"]
    B -->|"top 100 to 1000 documents"| X["Cross-encoder re-ranker"]
    X -->|"top 10 to 20 documents"| S["Select relevant text or summaries"]
    S --> L2["LLM generates from the evidence"]
    L2 --> R["Report, possibly with citations"]
```

1. **LLM** interprets the user's request and generates a search query.
2. **[[BM25]]** efficiently retrieves candidates from large collections. Fast, but limited language understanding.
3. **[[Cross-Encoders|Cross-encoder]]** re-ranks candidates. More sophisticated, but computationally expensive.
4. **LLM** generates a response using the retrieved documents rather than relying entirely on its training data.

This is [[Multi-Stage Retrieval]] with an LLM at each end. The notes also describe a simpler form: request → retrieve → supply top results or excerpts → instruct the model to use the evidence → generate.

**Traditional retrieval, for comparison**: keyword query → BM25 → ranked documents + snippets → user. Snippets help users decide which documents to inspect, and users reformulate if unsatisfied. In RAG the LLM takes over the querying, reading, and synthesizing that the user used to do.

## Why Use RAG?

It addresses two major [[Limitations of Large Language Models]]:

- **Outdated knowledge**: retrieval can provide recent information.
- **Missing private knowledge**: retrieval can supply organizational documents without retraining the model.

However, retrieval does not guarantee that the generated response will be correct.

| Closed-book generation | RAG |
| --- | --- |
| Uses knowledge stored in model parameters | Uses retrieved documents as evidence |
| No external sources provided | External evidence included in the prompt |
| Claims may be difficult to verify | Claims can be linked to document citations |
| May invent unsupported facts | Still susceptible to unsupported claims |

RAG grounds generation in retrieved evidence, but the model must still use that evidence correctly.

## Evidence-Based Prompts

A RAG prompt can instruct the model to:

- Answer the user's questions directly.
- Use only the provided documents.
- Cite sources supporting factual claims.
- Acknowledge insufficient or conflicting evidence.
- Produce a coherent response rather than merely listing facts.

Each retrieved document may include an identifier, title and source, and relevant text excerpts.

## Improving Generated Reports

1. **Generate**: produce the initial report from retrieved evidence.
2. **Verify**: check whether claims are supported by the cited documents.
3. **Revise**: correct unsupported statements, missing citations, or inconsistencies.

Asking an LLM to cite its sources does not guarantee that every citation supports the corresponding claim.

## Connections

- Choosing excerpts is the same job as building [[Query-Biased Summaries]], with a model as the reader instead of a person. Excerpts also save space in the [[Decoder Language Models#Context Windows|context window]].
- A poor ranking matters more here. A person skips an irrelevant result; irrelevant documents in the prompt may mislead generation.
- Judging whether the report is any good is its own hard problem: [[Evaluating RAG]].

## Source

- [[Lecture Notes#Traditional Retrieval vs. Retrieval-Augmented Generation (RAG)]]
- [[Lecture Notes#Reciprocal Rank Fusion, Large Language Models and RAG#Retrieval-Augmented Generation (RAG)]]
- [[Lecture Notes#RAG Prompting and Evidence]]

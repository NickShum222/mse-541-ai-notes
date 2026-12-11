---
tags:
  - concept
aliases:
  - Snippets
  - Query-Biased Summary
  - Static Summary
  - SERP
  - Search Engine Results Page
---

# Query-Biased Summaries

## Core Idea

A summary of a document generated **for a specific query**, showing the parts of the document that relate to what the user asked. It helps users judge relevance faster without changing the underlying ranking.

## Where Summaries Appear

A **SERP (Search Engine Results Page)** displays search results and their summaries. Results can be presented in two ways:

1. **Ranked lists**: short summaries of retrieved documents, which users click for more information.
2. **[[Retrieval-Augmented Generation]]**: retrieve documents, then use an LLM to generate a response based on them.

## Static vs Query-Biased

| Static summary | Query-biased summary |
| --- | --- |
| Generated once per document | Generated dynamically for each query |
| Independent of the query | Uses query terms to select relevant content |
| Often contains title and opening sentences | Contains title and high-scoring sentences |
| Same summary for every search | Changes depending on the information need |

Example: a document discussing both sharks and heart attacks shows the same static summary for either query, but different query-biased summaries.

## Evidence: Tombros and Sanderson (SIGIR 1998)

**Experiment**

- Undergraduate participants searched TREC documents.
- Each had **5 minutes** to identify as many relevant documents as possible.
- Compared static summaries with query-biased summaries.
- Both conditions allowed participants to open full documents.
- Summary lengths were controlled to make the comparison fair.

| Metric | Query-biased | Static |
| --- | --- | --- |
| Precision of participant judgments | 55.3% | 44.6% |
| Recall of relevant documents | 65.6% | 48.0% |
| Clicks through to full documents | 1.32% | 15.8% |

**Findings**

- Query-biased summaries improved both precision and recall.
- Users were much less likely to open full documents.
- Participants processed similar numbers of documents in both conditions.
- Summaries enabled faster relevance judgments without reading full documents.

Better summaries can substantially improve search efficiency even when the ranking stays the same.

> [!warning] Source note
> The lecture notes say summaries "improve each efficiency" and that RAG responds "based on the retrieved performance". These are read here as "search efficiency" and "retrieved documents".

## Query Term Highlighting

- Highlights matching query terms within the selected sentences.
- Helps users quickly see why a document matched.
- Reveals cases where query terms appear in an unrelated context.

## Intuition

A summary is the modern *surrogate* from [[Library Indexes and Catalogs#The Three Functions of an Index]]: something quick to scan that stands in for the real item. A static summary answers "what is this document?" A query-biased one answers the question the user actually has: "is this document about my need?"

## Connections

- Note the low click rate for the *better* condition. Read as an online metric, fewer clicks would look like a worse engine. It is a concrete case of "clicks ≠ satisfaction" ([[Online Evaluation and A-B Testing]]).
- Ranking measures such as [[NDCG]] cannot see this improvement. [[Time-Biased Gain]] can.
- Good summaries also soften a bad ranking, because users skip non-relevant results quickly: [[Interface Effects on Search Performance]].
- How they are built: [[Sentence Segmentation]], then [[Extractive Summarization and Sentence Scoring]], on text supplied by the [[Document Store]].

> [!note]- Supplementary
> The reading of the click rate as an online metric is an inference, not a statement in the lecture notes.

## Source

- [[Lecture Notes#Presenting Search Results]]
- [[Lecture Notes#Effectiveness of Query-Biased Summaries]]
- [[Lecture Notes#Query Term Highlighting]]

---
tags:
  - concept
aliases:
  - Information Need
  - Information Retrieval
  - Anomalous State of Knowledge
  - ASK
---

# Information Needs and Anomalous State of Knowledge

## Core Idea

**Information Retrieval (IR)** is finding information that satisfies a person's **information need**. The need exists in the person's head; a query is only their attempt to describe it. An **anomalous state of knowledge** (a concept associated with Nick Belkin) is the situation where a person has a need but does not know the right terminology to express it.

## Intuition

You search because you do not know something, so you are badly placed to describe exactly what you are missing.

Example: a parent recognizes their child's breathing symptoms but does not know the word *croup*.

This gap between need and query is the human side of [[Vocabulary Mismatch]]: the searcher's words and the document's (or indexer's) words differ even though both are about the same thing.

## Key Details

Before computers, people satisfied information needs with:

- Encyclopedias: general knowledge across many subjects.
- Almanacs: facts and statistics.
- Dictionaries: word definitions.
- Newspapers: news, movie listings, TV schedules.
- People: asking friends, family, or others.
- Manuals: instructions for appliances and equipment.

Libraries made large collections searchable by building indexes and catalogs, see [[Library Indexes and Catalogs]].

## Connections

- Only the person with the need can truly say whether a document satisfies it, which is why [[Relevance Judgments]] are subjective and expensive.
- Because a single query is a poor description, real users refine it over several queries. [[Relevance Feedback]] lets the engine help with that refinement.
- [[Retrieval-Augmented Generation]] changes who writes the query: an LLM interprets the user's chat request and produces the keyword query.

## Source

- [[Lecture Notes#Information Retrieval Before Computers]]
- [[Lecture Notes#Pre-Computer Information Sources]]
- [[Lecture Notes#Anomalous State of Knowledge]]

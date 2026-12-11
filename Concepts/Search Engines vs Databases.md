---
tags:
  - concept
aliases: []
---

# Search Engines vs Databases

## Core Idea

Both answer queries, but a database returns the *exact* set of rows satisfying a condition, while a [[Search Engine]] returns results ordered by *estimated* relevance. A database answer is objectively correct; a search result can be better or worse.

## Key Details

**Querying**

- **Explicit query**: the user directly enters a query.
- **Implicit query**: the user indirectly specifies what they want (e.g. clicking "More like this").
- **Formal query language**: requires specific syntax such as SQL.
- **Natural language queries**: search engines accept everyday language.

**Results**

| Database | Search Engine |
| --- | --- |
| Returns exact results matching query conditions | Returns results based on estimated relevance |
| Results are objectively correct | Results are subjectively evaluated by users |
| No concept of better or worse results | Results can vary in quality |
| Faster execution is always better | Speed can be traded for result quality |

**Speed vs. quality**

- Database: a faster query is always preferable because the result is the same.
- Search engine: a slower response may give better results and reduce the user's *overall* task completion time.
- The goal is to optimize task success, not just query response speed. [[User Effort as Time]] returns to this: Smucker's hypothesis for why people choose slower chat over faster search.

## Why It Matters

Two consequences run through the rest of the course:

- If speed can be traded for quality, it makes sense to spend cheap computation on many documents and expensive computation on few. That is [[Multi-Stage Retrieval]].
- If results have quality rather than correctness, unit tests are not enough. Quality has to be measured, which is the subject of [[Evaluating Search Engines]]. The same holds for AI systems generally: a correctly implemented system is not necessarily a good one.

## Source

- [[Lecture Notes#Search engine is not a database]]

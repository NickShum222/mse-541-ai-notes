---
tags:
  - concept
aliases:
  - Binary Document Store
  - Metadata Engine
  - Snippet Engine
---

# Document Store

## Core Idea

The component that holds the documents themselves and hands them back by document ID. The [[Inverted Index]] says *which* documents match; the document store supplies what is needed to *display* them.

## Role in Answering a Query

The document store combines two engines:

- **Metadata engine**: provides document metadata (title, date, document ID).
- **Snippet engine**: retrieves document text to generate relevant snippets.

How it works:

1. Ranking engine + lexicon produce a ranked list of documents for the query.
2. The metadata engine retrieves document information for display.
3. The snippet engine extracts relevant portions of each document to show in the results.

> [!warning] Source note
> The bullet introducing the two engines is malformed in the lecture notes ("The document store combines: - - Metadata Engine"). It is read here as: the document store combines a metadata engine and a snippet engine.

Step 3 is where [[Query-Biased Summaries]] are built, using [[Extractive Summarization and Sentence Scoring]]. Title plus snippet form the *surrogate* in the sense of [[Library Indexes and Catalogs#The Three Functions of an Index]].

## Binary Document Store

**Goal**: store and retrieve documents efficiently.

- **Old approach**: one file per document. Requires filesystem traversal and repeatedly opening and closing files.
- **New approach**: all documents in a single binary file, with a second file recording where each one starts.

| File | Purpose |
| --- | --- |
| `docs.bin` | Stores all compressed documents sequentially |
| `offsets.bin` | Stores the starting byte offset of each document, plus one final offset |

## Files as Byte Arrays

- A file is a sequence of bytes.
- **Seek**: move to a specific byte position in an open file.
- **Read**: retrieve a specified number of bytes starting at that position.

To fetch document $i$: read offsets $i$ and $i+1$, seek to offset $i$ in `docs.bin`, read (offset $i+1$ − offset $i$) bytes.

> [!note]- Supplementary
> The fetch procedure is spelled out here for clarity. The lecture notes give it explicitly only for postings lists, and state that `offsets.bin` holds one final offset. That extra offset is what lets the last document's length be computed the same way as every other.

## Connections

The inverted index uses the identical pattern (`index-offsets.bin` + `index.bin`), see [[Inverted Index#On-Disk File Structure]]. One idea, a flat data file plus an offsets file, serves both halves of the engine.

## Source

- [[Lecture Notes#Document Store]]
- [[Lecture Notes#Binary Document Store]]
- [[Lecture Notes#Binary Files and Disk Access]]

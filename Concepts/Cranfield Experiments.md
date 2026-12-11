---
tags:
  - concept
aliases:
  - Cranfield
  - Cranfield-Style Evaluation
  - Cranfield Paradigm
---

# Cranfield Experiments

## Core Idea

Experiments run by Cyril Cleverdon in the 1960s to compare IR systems scientifically. They contributed two things: a *method* for evaluating retrieval that is still in use, and the *finding* that plain words taken from the documents represent them about as well as elaborate human indexing.

## Cranfield-Style Evaluation

1. Create a document collection.
2. Gather information needs (queries).
3. Identify all relevant documents for each query.
4. Run the queries against different retrieval systems.
5. Measure how effectively each system retrieves the relevant documents.

Steps 1 to 3 produce what is now called a [[Test Collections|test collection]]. Once it exists, any number of systems can be compared without new human effort. This is the template for [[Offline Evaluation]].

## Cranfield 1: Catalog Organization

**Goal**: compare different catalog systems (see [[Library Indexes and Catalogs#Alphabetical vs Classified Catalogs]]).

**Findings**

- No significant performance difference between the four catalog systems.
- Most failures involved human indexing, searching, or catalog preparation errors.
- Only about 1 in 20 failures resulted from the indexing systems themselves.

**Takeaway**: how the catalog is organized has little impact. The question moved to how documents are *represented*.

## Cranfield 2: Document Representation

**Goal**: determine how documents should be represented using index terms.

**Findings**

- Single words drawn from the documents worked about as well as more complex indexing methods.
- Performance could primarily be improved using:
    - **Synonyms**: different words with the same meaning.
    - **Stems**: common forms underlying related words, e.g. `run, ran, running, runs, runner` → `run`.
- **Conflation** (combining different word forms into one representation) helps overcome [[Vocabulary Mismatch]] and improves recall.

**Takeaway**: words from the documents themselves can represent their contents. That result is what justifies [[Automatic Indexing]], and with it the whole [[Text Processing Pipeline]] of tokenizing and [[Stemming]].

## Why It Matters

Cranfield established IR as an experimental science: search quality is measured, not assumed (see [[Evaluating Search Engines]]). Its requirement to know *all* relevant documents does not scale to large collections, which is the problem [[Pooling]] at TREC was invented to solve.

## Source

- [[Lecture Notes#The Cranfield Experiments]]

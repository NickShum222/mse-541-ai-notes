---
tags:
  - concept
aliases: []
---

# Relevance Feedback

## Core Idea

The user tells the engine which results are relevant or non-relevant, and the engine uses that feedback to refine the query. It is extremely powerful, and it helps overcome [[Vocabulary Mismatch]].

## Process

1. The user submits a query.
2. The user views the results.
3. The user **submits feedback**, usually by ticking boxes, on which results are relevant and non-relevant.
4. The system builds **a new model of the query**. The classic way is the [[Rocchio Formula]].
5. The system runs the new query and **returns a new ranked list**.

Such systems usually hide results the user has already judged and keep track of those judgments in the interface.

## Intuition

A searcher may not know the right words ([[Information Needs and Anomalous State of Knowledge|anomalous state of knowledge]]) but can usually recognize a good document on sight. A relevant document contains the collection's own vocabulary for the topic. Feedback lets the engine borrow that vocabulary, turning recognition into a better query.

It is the automated version of the library patron who "tries alternative terms if nothing relevant is found" ([[Library Indexes and Catalogs#Subject Catalogs]]).

## Why Web Search Does Not Have It

As far as Smucker can tell:

- Web search works well enough that users never needed it.
- It was seen as cluttering the interface, or too few people used it.

It survives in tools for people with complex needs who will spend more effort to find what they want. **Chat is bringing it back**: you say "no, that's not what I'm looking for" and it tries again, or it asks you a question.

## A Little Feedback Beats a Lot of Cleverness

Because people are slow and expensive to study, research drifted to the automatic version, [[Pseudo-Relevance Feedback]]. But even a little real feedback will beat it and many other approaches, because the person says what kind of document they want.

Example: searching for an old classmate with a very common name. A chat model asked for hints, got them, and found the right person. Automatic feedback would only have found more of the same common name.

## The Same Loop, Used for Judging

The idea reappears in how test collections are built:

- **Manual runs**: humans refine queries and use feedback to uncover relevant documents that automatic methods miss ([[Pooling#Better Pooling Strategies]]).
- **[[Continuous Active Learning]]**: every human judgment becomes training data for a model that picks the next document to judge. This is relevance feedback run in a loop, with a classifier doing the query refinement.

## Source

- [[Lecture Notes#Types of Search Interaction]]
- [[Dec 3#Relevance feedback]]
- [[Dec 8#Real feedback beats all of it]]

---
tags:
  - concept
aliases:
  - Card Catalog
  - Subject Catalog
  - Classified Catalog
  - Surrogate
---

# Library Indexes and Catalogs

## Core Idea

Libraries solved search before computers by building **indexes**: compact descriptions of items that can be scanned quickly and that point to where the real item is. Every part of a modern results page has an ancestor here.

## The Three Functions of an Index

A small library can number its books and keep a list describing each one. That list provides:

1. **Surrogate (proxy)**: a compact representation of an item that can be scanned quickly.
2. **Location**: a way to find the actual item using its number.
3. **Inspection**: once located, the item can be examined to determine its relevance.

| Function | Modern search engine |
| --- | --- |
| Surrogate | Titles and snippets, see [[Query-Biased Summaries]] |
| Location | Hyperlinks to the original documents |
| Inspection | The user opens the document to check whether it satisfies the need |

## Card Catalogs

Larger libraries organized book information on physical cards. Each card held book information and a **call number** to locate the book.

| Catalog | Organized by | Purpose |
| --- | --- | --- |
| Title | Book title | Find a specific book |
| Author | Author name | Find books by an author |
| Subject | Topic or subject | Find books related to an information need |

- Title and author catalogs support **known-item search**: the user already knows what they want.
- Subject catalogs support searching for information *about a topic* without knowing which book to find.

## Subject Catalogs

A subject catalog (subject index) organizes books by words or phrases describing their contents.

**Patron's role**

1. Starts with an [[Information Needs and Anomalous State of Knowledge|information need]].
2. Thinks of words or phrases describing relevant books.
3. Searches the subject catalog.
4. Tries alternative terms if nothing relevant is found.

**Librarian's role**

1. Anticipates the community's information needs.
2. Chooses which books to acquire.
3. Identifies key subjects for each book.
4. Creates subject cards for those subjects.

The librarian and the patron choose their terms independently. When the terms differ, a relevant book is missed. This is the original form of [[Vocabulary Mismatch]]. How many subject cards to create per book is the first appearance of the [[Precision and Recall]] trade-off.

## Alphabetical vs Classified Catalogs

- **Alphabetical catalogs** organize subject cards alphabetically.
- **Classified catalogs** organize cards using a predefined hierarchical classification scheme.

Both can use the same index terms. The difference is how the cards are *organized*, not necessarily how documents are *represented*. The [[Cranfield Experiments]] tested whether that organization matters and found that it barely does.

## Connections

- A subject catalog is a hand-built map from terms to books. The [[Inverted Index]] is the same structure built by machine, from terms to documents.

## Source

- [[Lecture Notes#Indexing and Catalogs]]
- [[Lecture Notes#Card Catalog]]
- [[Lecture Notes#Subject Catalogs and Information Needs]]
- [[Lecture Notes#Classified Catalogs]]

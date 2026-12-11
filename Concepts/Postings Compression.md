---
tags:
  - concept
aliases:
  - Gap Encoding
  - Delta Encoding
  - Variable-Byte Encoding
  - v-byte
---

# Postings Compression

## Core Idea

Instead of storing full document IDs in a [[Inverted Index#Postings List|postings list]], store the **gaps** between consecutive IDs, then encode those small numbers in as few bytes as possible.

## Example

```
Original IDs:  3, 12, 67, 223, 5002
Gap-encoded:   3,  9, 55, 156, 4779
```

The first value is kept as is. Each later value is the difference from the previous ID. Decoding is a running sum.

## Key Details

- Smaller numbers generally require fewer bytes.
- **Variable-byte (v-byte) encoding** stores integers using different numbers of bytes depending on their size.
- Compression reduces disk usage and can improve retrieval speed by reducing disk reads.

## Intuition

Gap encoding only works because postings lists are sorted by ascending document ID. That is one of the two reasons for sorting them.

> [!note]- Supplementary
> Not stated in the lecture notes: the benefit is largest where it is most needed. By [[Zipf's Law]], a few terms occur in a large share of documents. Their lists are the longest, and because the documents are dense in ID space, their gaps are the smallest.

Compression makes the index both smaller and faster, which is counterintuitive: decoding costs CPU, but reading fewer bytes from disk saves more.

## Source

- [[Lecture Notes#Postings Compression]]

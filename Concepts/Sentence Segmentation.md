---
tags:
  - concept
aliases:
  - Sentence Splitting
  - pySBD
---

# Sentence Segmentation

## Core Idea

Splitting a document into sentences, the first step of building a summary. Splitting on punctuation alone produces errors, because a period does not always end a sentence.

## Challenges

| Problem | Examples |
| --- | --- |
| Honorifics | `Mr.`, `Mrs.`, `Dr.` |
| Abbreviations | `vs.`, `e.g.`, `i.e.`, `et al.` |
| Acronyms | `U.S.A.` |
| Ellipses | `...` |
| Markup | Paragraph and heading boundaries |

- HTML markup can provide reliable boundaries between paragraphs and headings.
- Libraries such as **pySBD** use rules to handle these cases.

## Simple Course Approach

The course has successfully used a simpler method:

1. Remove markup tags.
2. Split on `.`, `?`, and `!`.
3. Optionally discard or merge fragments containing fewer than 5 words.
4. Store both:
    - **Original sentence**: used for display.
    - **Tokenized sentence**: used for scoring.

## Intuition

Step 3 is what makes the crude split good enough: most wrong splits (`Mr.`, `U.S.A.`) leave very short fragments, so the length filter cleans them up. And a bad boundary only makes one snippet slightly awkward; it does not affect the ranking.

> [!note]- Supplementary
> This explanation of why the simple approach works is an addition to the lecture notes.

## Connections

- The scored sentences go to [[Extractive Summarization and Sentence Scoring]].
- Step 1 throws away the headings that the $h$ feature needs, so using that feature means detecting headings before the markup is removed.

## Source

- [[Lecture Notes#Sentence Segmentation]]

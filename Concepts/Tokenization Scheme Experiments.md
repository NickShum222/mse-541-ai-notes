---
tags:
  - concept
aliases:
  - Trieschnigg et al. 2007
  - Tokenization Evaluation
---

# Tokenization Scheme Experiments

## Core Idea

Trieschnigg et al. (SIGIR 2007) measured how much the choice of tokenizer changes retrieval quality. The answer: a lot. Bad tokenization costs up to 30% of MAP, and a carefully built tokenizer gains 24% over a reasonable baseline.

## Setup

- Two collections: a **genomics** collection (biomedical documents) and a **newswire** collection (news articles similar to the course's LA Times data).
- Measure: Mean Average Precision, see [[Average Precision#Mean Average Precision (MAP)]]. Higher is better.
- Baseline **LL**: lowercase + contiguous sequences of letters.
- Numbers below are for newswire retrieval using TF-IDF.

## Results

| Scheme | Description | Change vs LL | Statistically significant? |
| --- | --- | --- | --- |
| W | Whitespace only | −30% | Yes (worse) |
| LW | Lowercase + whitespace only | −26% | Yes (worse) |
| L | Letters only, preserve case | −4% | No |
| LD | Letters and digits, preserve case | −3% | No |
| LL | Lowercase + letters only | Baseline | |
| LLD | Lowercase + letters and digits (**course scheme**) | +1% | Yes |
| SLLD | Lowercase, separate letters and digits | +1% | Yes |
| LLSW | LL + stopword removal | +3% | Yes |
| COM | Compound tokenizer | +4% | Yes |
| LLP | LL + Porter stemming | +21% | No |
| CUS | Custom: compound + stopword removal + Porter stemming | +24% | Yes |
| TGLL | Replace Greek letters with words | (no figure in notes) | |

> [!warning] Source note
> The lecture notes describe this study in two places with small differences. One says the custom tokenizer improved results by "approximately 23–24%"; the results table says +24%. One describes SLLD as "improved performance"; the table gives +1%. The table values are used here.

## Findings

**Lowercasing**

- Generally improves matching.
- Preserving capitalization performed worse, though those differences were not statistically significant.

**Letters and digits**

- The course's LLD scheme keeps terms like `cd28` together.
- About +1% on news, small but statistically significant.

**Whitespace-only splitting**

- Substantially worse.
- Punctuation stays attached to words and prevents useful matches.

**Compound tokenization (COM)**

- Emits both the individual components and a combined token:

```
U.S.A. → u, s, a, usa
```

- Individual components improve recall by matching lexical variations.
- The combined token improves precision by preserving the full expression.

**Greek-letter replacement (TGLL)**

- Converting `κ` to `kappa` lets queries match documents that write the same term differently.

**Porter stemming (LLP)**

- +21% MAP, but not statistically significant. The instructor suggests this is due to varying effects across queries.

**Custom tokenizer (CUS)**

- Combines compound tokenization, stopword removal, and Porter stemming.
- +24%, statistically significant. Strongest result in the study.
- Keeps both full terms and smaller components to balance precision and recall.

## What to Take From It

- Tokenization quality carries through to every ranker built on top. [[BM25]] with a reasonable word-based tokenizer performs well; with whitespace-only tokenization it performs poorly because punctuation and capitalization remain. [[Byte Pair Encoding]] works with BM25 but is not recommended over a carefully designed retrieval tokenizer.
- COM is a deliberate answer to the [[Precision and Recall]] trade-off: instead of choosing between splitting and not splitting, index both.
- LLP vs LLD is the clearest example in the course of why effect size and reliability are different questions: a +21% change was not significant and a +1% change was. See [[Practical vs Statistical Significance]].

## Source

- [[Lecture Notes#Evaluating Tokenization Schemes]]
- [[Lecture Notes#Tokenization Experiment Results]]
- [[Lecture Notes#Tokenization and BM25]]

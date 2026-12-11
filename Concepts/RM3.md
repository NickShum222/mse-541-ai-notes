---
tags:
  - concept
aliases:
  - Relevance Models
  - Relevance Model
  - Feedback Model
---

# RM3

## Core Idea

RM3 is the course's main example of [[Pseudo-Relevance Feedback]]. It has worked well and held up over time, though it is not the only method. It builds a model of what a relevant document looks like from the top-ranked documents, keeps its most important words, and **mixes them back into the original query**.

## Steps

1. **Retrieve** documents for the query $Q$.
2. **Keep the top $k$** (usually 10 to 20) as the feedback set $F$.
3. **Weight each document** by $p_D$, based on its retrieval score. A higher-ranked document counts for more.
4. **Give each document a term distribution**, the maximum likelihood estimate:

$$
P(w \mid D) = \frac{tf(w, D)}{|D|}
$$

5. **Form the feedback model**, usually removing stopwords and very frequent words:

$$
R(w) = \sum_{D \in F} p_D\, P(w \mid D)
$$

6. **Keep the top $K$ terms** (usually 10 to 50).
7. **Mix with the original query** to get a weight $\theta_w$ for each term.
8. **Rank the collection** with the weighted query:

$$
score(D) = \sum_{w} \theta_w\, g(w, D)
$$

where $g(w, D)$ is a per-document term score, such as [[BM25]]'s.

A **weighted query** is nothing exotic: if repeated query words are counted, `shark shark attacks` gives `shark` twice the weight of `attacks`. RM3 just sets the weights automatically.

**Do not confuse the two k's**: lowercase $k$ counts *documents*, capital $K$ counts *terms*.

## Intuition

If all feedback documents had equal weight and length, RM3 would be like concatenating them into one document and counting words. The document weights and length normalization refine that count.

| Step | Why |
| --- | --- |
| Weight documents | They are only *assumed* relevant, and the scores say how related each is to the query |
| Remove stopwords | Otherwise `the` and `of` flood the new query. Comes from practice, not math |
| Keep only $K$ terms | Words shared by several documents are reliable; short queries are fast; works better in practice |
| Keep the original query | It is the user's best evidence of what is relevant. **Without it, RM3 works nowhere near as well** |

## The Mixture Formula

The new query is a **linear interpolation** of the original query and the feedback model:

$$
P(w \mid Q') = (1-\lambda)\, P(w \mid Q) + \lambda \sum_{i} P(M_i \mid Q)\, P(w \mid M_i)
$$

| Symbol | Meaning |
| --- | --- |
| $\lambda$ | How much to discount the original query. Usually about 0.5 |
| $P(w \mid Q)$ | The original query, often with equal weight on each word |
| $M_i$ | A model, usually a feedback document |
| $P(M_i \mid Q)$ | How similar that document is to the query ($p_D$ above) |
| $P(w \mid M_i)$ | Its term distribution |

## Example

Query: `shark attacks`.

1. Take BM25's top 10. Divide each score by the sum of the 10 scores, so the weights sum to 1.
2. Count words in each document, normalize by length, and combine using the weights. If a word has probability 0.5 in a document weighted 0.1 and 0.6 in one weighted 0.2, these two contribute $0.1 \times 0.5 + 0.2 \times 0.6 = 0.17$.
3. Remove stopwords and keep the top 10 to 50 words, such as `beach` and `hospital`.
4. With $\lambda = 0.5$, the original query keeps half the weight, so `shark` and `attacks` stay the most important words and the new ones support them.

## Connections

- It is the [[Rocchio Formula]] with two changes: documents are assumed relevant, and each has **its own weight**. Keeping the original query follows the Cornell TREC-2 work.
- Without its practical tricks, it reduces to a few matrix products: [[Matrix View of RM3]].
- [[TF-IDF]] still matters: $\theta_w$ weights the *query* side, while $g(w, D)$ still supplies TF and IDF.

**History.** Lavrenko and Croft proposed relevance models in 2001. James Allan suggested mixing in the original query, and RM3 was built for TREC 2004. Relevance models come from the language-modelling approach, which ranks by *query likelihood*, but BM25 scores work too.

## Source

- [[Dec 8#RM3, step by step]]
- [[Dec 8#The same thing, more math-like]]
- [[Dec 8#Questions from the class]]
- [[Dec 8#RM3]]

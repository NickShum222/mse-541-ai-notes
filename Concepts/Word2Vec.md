---
tags:
  - concept
aliases:
  - Skip-gram
  - Skip-gram with Negative Sampling
  - CBOW
  - Negative Sampling
---

# Word2Vec

## Core Idea

**Word2Vec (2013)** learns [[Word Embeddings]] by training a model to predict whether two words occur in the same context. The prediction task is a pretext. Once trained, the classifier is thrown away and the learned vectors are kept.

- **Skip-gram**: predicts surrounding context words from a target word.
- **CBOW**: another Word2Vec architecture that predicts the target word from its context.

The lecture focuses on **Skip-gram with Negative Sampling**.

## Intuition

To predict well, words that appear in similar contexts must end up with similar vectors. So the [[Distributional Hypothesis and Co-occurrence Matrices|distributional hypothesis]] is enforced by the training objective, in a few hundred dense dimensions instead of a vocabulary-sized sparse row.

## Generating Training Data

A context window slides across the corpus:

```
... tablespoon of [apricot] jam a ...
       ↑       ↑     ↑      ↑   ↑
    context  context target context context
```

For the target `apricot`:

- **Positive examples**: `tablespoon`, `of`, `jam`, `a`.
- **Negative examples**: sampled words unlikely to appear in its context, such as `dog` or `oil`.

This yields large amounts of training data from raw text, without human labelling.

### Negative Sampling

Negatives are sampled according to word frequency:

$$
P_{neg}(w)\propto U(w)^{\frac{3}{4}}
$$

where $U(w)$ is the word's frequency distribution.

- Common words are sampled more often.
- The $\frac{3}{4}$ exponent gives rare words a better chance than their raw frequency, softening the skew of [[Zipf's Law]].
- Word2Vec generally does not deliberately choose hard negatives.

> [!warning] Source note
> The notes describe negatives both as "words unlikely to appear in its context" and as words sampled by frequency. The sampling does not check the context. A random word is simply unlikely to be a true context word.

## Model

Word2Vec learns two matrices:

| Matrix | Purpose |
| --- | --- |
| $W$ | Embeddings for target words |
| $C$ | Embeddings for context words |

- Both contain a vector for every word in the vocabulary.
- Embeddings have far fewer dimensions than the vocabulary size.
- Each word has both a target embedding and a context embedding.

(This $C$ is unrelated to the document-term matrix $C$ used elsewhere in the course.)

The dot product of target and context embeddings is turned into a probability by the **sigmoid function**:

$$
\sigma(x)=\frac{1}{1+e^{-x}}
$$

$$
P(+ \mid w,c) = \sigma(\mathbf{c} \cdot \mathbf{w})
$$

- $\mathbf{w}$: target word embedding
- $\mathbf{c}$: context word embedding
- $P(+ \mid w,c)$: probability that the pair is a positive context example

## Loss Function

For one positive context word and $k$ negative samples:

$$
L = -\log\left[P(+\mid w,c_{pos}) \prod_{i=1}^{k}P(-\mid w,c_{neg_i}) \right]
$$

Minimizing the loss means:

- Increasing the probability of positive word-context pairs.
- Increasing the probability that negative pairs are classified as negative.

Why the negative logarithm?

- Converts products of probabilities into sums of logarithms.
- Avoids numerical problems from multiplying many small probabilities.
- Produces a loss that approaches zero as predictions improve.

## Training with Stochastic Gradient Descent

1. Initialize embedding matrices with random values.
2. Generate positive and negative training examples.
3. Compute predicted probabilities and loss.
4. Calculate gradients.
5. Update the involved word vectors to reduce loss.
6. Repeat across the training data.

The course does not require deriving the gradients, only understanding the training process.

## What It Produces

A word's representation can be taken from:

- Its target embedding $\mathbf{w}_{i}$, or
- The combination $\mathbf{w}_{i}+\mathbf{c}_{i}$

These vectors can improve other language processing tasks. The famous example:

$$
\mathbf{king}-\mathbf{man}+\mathbf{woman} \approx\mathbf{queen}
$$

- Suggests that word relationships can be represented geometrically.
- However, these examples were selectively chosen and do not consistently generalize.

## Connections

- **Self-generated labels** are the pattern to remember. [[BERT Pre-Training and Fine-Tuning|BERT]] hides tokens and [[Decoder Language Models]] predict the next token; all three turn raw text into training data for free.
- **Choice of negatives** matters more in retrieval. Random negatives are enough to learn general word similarity, but [[Dense Passage Retrieval]] needs hard negatives to learn fine relevance distinctions.
- Each word gets **one** vector regardless of context, the limitation contextual models such as [[BERT]] remove.

## Source

- [[Lecture Notes#Word2Vec]]
- [[Lecture Notes#Generating Training Data]]
- [[Lecture Notes#Word2Vec Model and Training]]
- [[Lecture Notes#What Word2Vec Produces]]

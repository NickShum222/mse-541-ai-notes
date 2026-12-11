---
tags:
  - concept
aliases:
  - Temperature
  - Greedy Decoding
  - Token Sampling
---

# Temperature and Token Sampling

## Core Idea

A [[Decoder Language Models|decoder language model]] produces probabilities for possible next tokens. **Temperature** ($\tau$) controls how sharp or flat that distribution is before a token is sampled.

## Mathematical Formulation

$$
P_i=\text{softmax}\left(\frac{z_i}{\tau}\right)
$$

where $z_{i}$ is the logit for token $i$.

| Temperature | Effect |
| --- | --- |
| $\tau=0$ | Greedy decoding: choose the highest-probability token |
| $0<\tau<1$ | Sharper distribution, favours likely tokens |
| $\tau=1$ | Original probability distribution |
| $\tau>1$ | Flatter distribution, increases chances of less likely tokens |

$\tau = 0$ would divide by zero, so it is a convention for greedy decoding rather than a value put into the formula.

> [!note]- Supplementary
> Worked example, not from the lecture. Two candidate tokens with logits 2 and 1:
>
> | $\tau$ | Scaled logits | Probabilities |
> | --- | --- | --- |
> | 0.5 | 4, 2 | 0.88, 0.12 |
> | 1 | 2, 1 | 0.73, 0.27 |
> | 2 | 1, 0.5 | 0.62, 0.38 |

## Intuition

Dividing logits by a small number stretches the gaps between them, and softmax turns bigger gaps into more lopsided probabilities. The order of the tokens never changes, only how often the less likely ones get picked.

**Temperature controls the randomness of token selection, not the knowledge stored in the model.** Setting it to 0 makes output more repeatable, not more correct, so it does not cure hallucination ([[Limitations of Large Language Models]]).

## Connections

- The softmax is the same function used to train [[Sentence-BERT]]; temperature only rescales its input.
- Constrained decoding also works on this distribution, by setting invalid tokens to zero before selecting: [[Fine-Tuning Large Language Models#Structured Outputs]].

## Source

- [[Lecture Notes#Temperature and Token Sampling]]

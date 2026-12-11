---
tags:
  - concept
aliases:
  - Correct vs Relevant
  - Misinformation
---

# Relevance vs Correctness

## Core Idea

A result can be **relevant** (about what the user asked) and still be **incorrect**. When people use search to make decisions, what matters is whether they decide well, not only whether the results are on topic.

## Example: Do Insoles Help Back Pain?

The first ten results:

- **Nine say yes**, including Dr. Scholl's, which makes insoles.
- **One says no**: the LA Times, citing a Cochrane report of peer-reviewed research.

Any user would call **all ten relevant**: they all address insoles and back pain. Which ones are *correct* is a separate issue.

## Three Kinds of Result

| | Looks relevant to the user? | Effect on the decision |
| --- | --- | --- |
| Relevant and correct | Yes | Helps |
| **Relevant but incorrect** | **Yes** | **Harms** |
| Truly non-relevant (e.g. shark attacks) | No | None: people ignore it |

You could label incorrect documents "non-relevant". But that category would then hold two different things: results people ignore, and results that mislead them.

## Intuition

You might think you can tell correct information from incorrect, but people generally cannot. They can see that a result is about their question, not whether it is right.

## Connections

- Does this actually change what people decide? Yes: [[How Search Results Influence Decisions]].
- Standard measures cannot express it. Gain is never negative ([[Cumulative Gain#No Negative Gain]]), so a harmful document scores at worst zero. The alternative is in [[Reducing Health Misinformation in Search]].
- It needs a different label: *correctness*, one of the types of [[Relevance Judgments]].
- Compare [[Limitations of Large Language Models#Hallucinations|hallucination]], where a language model generates plausible but incorrect information.

## Source

- [[Dec 8#Health search: relevant is not the same as correct]]
- [[Dec 8#Do insoles help back pain?]]
